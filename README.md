#include <iostream>
#include <fstream>
#include <vector>
#include <string>
#include <sstream>
#include <iomanip>
#include <limits>

using namespace std;

class Room {
public:
    int roomNumber;
    string type;
    double pricePerNight;
    bool isBooked;

    Room() : roomNumber(0), type(""), pricePerNight(0.0), isBooked(false) {}

    Room(int num, string t, double price, bool booked = false)
        : roomNumber(num), type(t), pricePerNight(price), isBooked(booked) {}

    string serialize() const {
        return to_string(roomNumber) + "|" + type + "|" +
               to_string(pricePerNight) + "|" + (isBooked ? "1" : "0");
    }

    static Room deserialize(const string& line) {
        stringstream ss(line);
        string numStr, t, priceStr, bookedStr;
        getline(ss, numStr, '|');
        getline(ss, t, '|');
        getline(ss, priceStr, '|');
        getline(ss, bookedStr, '|');
        return Room(stoi(numStr), t, stod(priceStr), bookedStr == "1");
    }
};

class Booking {
public:
    string guestName;
    string phone;
    int roomNumber;
    string checkInDate;
    int nights;

    Booking() : guestName(""), phone(""), roomNumber(0), checkInDate(""), nights(0) {}

    Booking(string name, string ph, int rNum, string date, int n)
        : guestName(name), phone(ph), roomNumber(rNum), checkInDate(date), nights(n) {}

    string serialize() const {
        return guestName + "|" + phone + "|" + to_string(roomNumber) + "|" +
               checkInDate + "|" + to_string(nights);
    }

    static Booking deserialize(const string& line) {
        stringstream ss(line);
        string name, ph, rNumStr, date, nightsStr;
        getline(ss, name, '|');
        getline(ss, ph, '|');
        getline(ss, rNumStr, '|');
        getline(ss, date, '|');
        getline(ss, nightsStr, '|');
        return Booking(name, ph, stoi(rNumStr), date, stoi(nightsStr));
    }
};

class HotelSystem {
private:
    vector<Room> rooms;
    vector<Booking> bookings;
    const string ROOMS_FILE = "rooms.txt";
    const string BOOKINGS_FILE = "bookings.txt";

    Room* findRoom(int roomNumber) {
        for (auto& r : rooms) {
            if (r.roomNumber == roomNumber) return &r;
        }
        return nullptr;
    }

    void seedDefaultRooms() {
        rooms = {
            Room(101, "Single", 1500.0, false),
            Room(102, "Single", 1500.0, false),
            Room(201, "Double", 2500.0, false),
            Room(202, "Double", 2500.0, false),
            Room(301, "Suite",  4500.0, false)
        };
        saveRooms();
    }

public:
    HotelSystem() {
        loadData();
    }

    void loadData() {
        rooms.clear();
        bookings.clear();

        ifstream rIn(ROOMS_FILE);
        if (!rIn.is_open()) {
            seedDefaultRooms();
        } else {
            string line;
            while (getline(rIn, line)) {
                if (!line.empty()) rooms.push_back(Room::deserialize(line));
            }
        }

        ifstream bIn(BOOKINGS_FILE);
        if (bIn.is_open()) {
            string line;
            while (getline(bIn, line)) {
                if (!line.empty()) bookings.push_back(Booking::deserialize(line));
            }
        }
    }

    void saveRooms() const {
        ofstream rOut(ROOMS_FILE);
        for (const auto& r : rooms) {
            rOut << r.serialize() << "\n";
        }
    }

    void saveBookings() const {
        ofstream bOut(BOOKINGS_FILE);
        for (const auto& b : bookings) {
            bOut << b.serialize() << "\n";
        }
    }

    void showFreeRooms() const {
        cout << "\n--- Available (Free) Rooms ---\n";
        cout << left << setw(10) << "Room No"
             << setw(12) << "Type"
             << "Rate/Night\n";
        cout << string(36, '-') << "\n";

        bool anyFree = false;
        for (const auto& r : rooms) {
            if (!r.isBooked) {
                anyFree = true;
                cout << left << setw(10) << r.roomNumber
                     << setw(12) << r.type
                     << fixed << setprecision(2) << r.pricePerNight << "\n";
            }
        }
        if (!anyFree) cout << "No free rooms available right now.\n";
    }

    void bookRoom() {
        showFreeRooms();

        int roomNum, nights;
        string guest, phone, date;

        cout << "\nEnter Room Number to book: ";
        if (!(cin >> roomNum)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid room number.\n";
            return;
        }

        Room* room = findRoom(roomNum);
        if (room == nullptr) {
            cout << "Error: Room does not exist.\n";
            return;
        }
        if (room->isBooked) {
            cout << "Error: Room " << roomNum << " is already booked!\n";
            return;
        }

        cin.ignore(numeric_limits<streamsize>::max(), '\n');
        cout << "Enter Guest Name: ";
        getline(cin, guest);

        cout << "Enter Phone Number: ";
        getline(cin, phone);

        cout << "Enter Check-in Date (YYYY-MM-DD): ";
        getline(cin, date);

        cout << "Enter Number of Nights: ";
        if (!(cin >> nights) || nights <= 0) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Error: Nights must be at least 1.\n";
            return;
        }

        room->isBooked = true;
        bookings.emplace_back(guest, phone, roomNum, date, nights);

        saveRooms();
        saveBookings();

        cout << "\nRoom " << roomNum << " booked successfully for " << guest << "!\n";
    }

    void checkOutAndBill() {
        int roomNum;
        cout << "Enter Room Number to check out: ";
        if (!(cin >> roomNum)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid room number.\n";
            return;
        }

        Room* room = findRoom(roomNum);
        if (room == nullptr || !room->isBooked) {
            cout << "Error: Room " << roomNum << " is not currently booked.\n";
            return;
        }

        for (size_t i = 0; i < bookings.size(); ++i) {
            if (bookings[i].roomNumber == roomNum) {
                double totalBill = bookings[i].nights * room->pricePerNight;

                cout << "\n========= HOTEL BILL =========\n";
                cout << "Guest Name   : " << bookings[i].guestName << "\n";
                cout << "Phone        : " << bookings[i].phone << "\n";
                cout << "Room Number  : " << roomNum << " (" << room->type << ")\n";
                cout << "Check-in     : " << bookings[i].checkInDate << "\n";
                cout << "Nights       : " << bookings[i].nights << "\n";
                cout << "Rate/Night   : " << fixed << setprecision(2) << room->pricePerNight << "\n";
                cout << "------------------------------\n";
                cout << "TOTAL BILL   : " << fixed << setprecision(2) << totalBill << "\n";
                cout << "==============================\n";

                bookings.erase(bookings.begin() + i);
                room->isBooked = false;

                saveRooms();
                saveBookings();
                return;
            }
        }
    }

    void listCurrentBookings() const {
        cout << "\n--- Current Active Bookings ---\n";
        if (bookings.empty()) {
            cout << "No active bookings.\n";
            return;
        }
        cout << left << setw(8) << "Room"
             << setw(18) << "Guest"
             << setw(14) << "Phone"
             << setw(13) << "Check-in"
             << "Nights\n";
        cout << string(60, '-') << "\n";
        for (const auto& b : bookings) {
            cout << left << setw(8) << b.roomNumber
                 << setw(18) << b.guestName
                 << setw(14) << b.phone
                 << setw(13) << b.checkInDate
                 << b.nights << "\n";
        }
    }
};

int main() {
    HotelSystem hotel;
    int choice;

    while (true) {
        cout << "\n===== HOTEL MANAGEMENT SYSTEM =====\n";
        cout << "1. Show Free Rooms\n";
        cout << "2. Book a Room\n";
        cout << "3. Check Out and Bill\n";
        cout << "4. List Current Bookings\n";
        cout << "5. Exit\n";
        cout << "Choose an option: ";

        if (!(cin >> choice)) {
            cin.clear();
            cin.ignore(numeric_limits<streamsize>::max(), '\n');
            cout << "Invalid input. Enter a number (1-5).\n";
            continue;
        }

        switch (choice) {
            case 1: hotel.showFreeRooms(); break;
            case 2: hotel.bookRoom(); break;
            case 3: hotel.checkOutAndBill(); break;
            case 4: hotel.listCurrentBookings(); break;
            case 5: cout << "Goodbye!\n"; return 0;
            default: cout << "Invalid choice. Try again.\n";
        }
    }
}
