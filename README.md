#include <iostream>
#include <fstream>
#include <sstream>
#include <vector>
#include <string>
#include <iomanip>
#include <limits>

using namespace std;

class Room {
public:
    int number;
    string type;
    double pricePerNight;
    bool booked;

    Room(int num = 0, string t = "", double price = 0.0, bool isBooked = false)
        : number(num), type(t), pricePerNight(price), booked(isBooked) {}
};

struct Booking {
    string guestName;
    string phone;
    int roomNumber;
    string checkInDate;
    int nights;
};

class HotelSystem {
private:
    vector<Room> rooms;
    vector<Booking> bookings;
    const string roomsFile = "rooms.txt";
    const string bookingsFile = "bookings.txt";

    void clearInput() {
        cin.clear();
        cin.ignore(numeric_limits<streamsize>::max(), '\n');
    }

    Room* findRoom(int roomNum) {
        for (auto& r : rooms) {
            if (r.number == roomNum) return &r;
        }
        return nullptr;
    }

public:
    HotelSystem() {
        loadData();
        if (rooms.empty()) {
            rooms = {
                {101, "Standard", 1500.0, false},
                {102, "Standard", 1500.0, false},
                {201, "Deluxe", 2800.0, false},
                {202, "Deluxe", 2800.0, false},
                {301, "Suite", 4500.0, false}
            };
            saveData();
        }
    }

    void loadData() {
        rooms.clear();
        bookings.clear();

        ifstream rIn(roomsFile);
        string line;
        while (getline(rIn, line)) {
            if (line.empty()) continue;
            stringstream ss(line);
            string numStr, type, priceStr, bookedStr;
            if (getline(ss, numStr, '|') &&
                getline(ss, type, '|') &&
                getline(ss, priceStr, '|') &&
                getline(ss, bookedStr)) {
                rooms.emplace_back(
                    stoi(numStr),
                    type,
                    stod(priceStr),
                    bookedStr == "1"
                );
            }
        }

        ifstream bIn(bookingsFile);
        while (getline(bIn, line)) {
            if (line.empty()) continue;
            stringstream ss(line);
            string name, phone, roomStr, date, nightsStr;
            if (getline(ss, name, '|') &&
                getline(ss, phone, '|') &&
                getline(ss, roomStr, '|') &&
                getline(ss, date, '|') &&
                getline(ss, nightsStr)) {
                bookings.push_back({
                    name,
                    phone,
                    stoi(roomStr),
                    date,
                    stoi(nightsStr)
                });
            }
        }
    }

    void saveData() const {
        ofstream rOut(roomsFile, ios::trunc);
        for (const auto& r : rooms) {
            rOut << r.number << "|" << r.type << "|"
                 << fixed << setprecision(2) << r.pricePerNight << "|"
                 << (r.booked ? "1" : "0") << "\n";
        }

        ofstream bOut(bookingsFile, ios::trunc);
        for (const auto& b : bookings) {
            bOut << b.guestName << "|" << b.phone << "|"
                 << b.roomNumber << "|" << b.checkInDate << "|"
                 << b.nights << "\n";
        }
    }

    void showFreeRooms() const {
        cout << "\n--- Available Rooms ---\n";
        bool anyFree = false;
        for (const auto& r : rooms) {
            if (!r.booked) {
                cout << "Room " << r.number << " (" << r.type << ") - "
                     << fixed << setprecision(2) << r.pricePerNight << " / night\n";
                anyFree = true;
            }
        }
        if (!anyFree) {
            cout << "No rooms are currently available.\n";
        }
    }

    void bookRoom() {
        showFreeRooms();
        int roomNum;
        cout << "\nEnter room number to book: ";
        if (!(cin >> roomNum)) {
            clearInput();
            cout << "Invalid input.\n";
            return;
        }
        clearInput();

        Room* room = findRoom(roomNum);
        if (!room) {
            cout << "Room not found.\n";
            return;
        }
        if (room->booked) {
            cout << "Room " << roomNum << " is already booked.\n";
            return;
        }

        Booking b;
        b.roomNumber = roomNum;
        cout << "Guest Name: ";
        getline(cin, b.guestName);
        cout << "Phone Number: ";
        getline(cin, b.phone);
        cout << "Check-in Date (YYYY-MM-DD): ";
        getline(cin, b.checkInDate);
        cout << "Number of Nights: ";
        if (!(cin >> b.nights) || b.nights <= 0) {
            clearInput();
            cout << "Nights must be a positive number.\n";
            return;
        }
        clearInput();

        room->booked = true;
        bookings.push_back(b);
        saveData();
        cout << "Booking confirmed for " << b.guestName << " in Room " << roomNum << ".\n";
    }

    void checkOutAndBill() {
        int roomNum;
        cout << "\nEnter room number for check-out: ";
        if (!(cin >> roomNum)) {
            clearInput();
            cout << "Invalid input.\n";
            return;
        }
        clearInput();

        Room* room = findRoom(roomNum);
        if (!room || !room->booked) {
            cout << "Room " << roomNum << " is not currently booked.\n";
            return;
        }

        int foundIndex = -1;
        for (size_t i = 0; i < bookings.size(); ++i) {
            if (bookings[i].roomNumber == roomNum) {
                foundIndex = static_cast<int>(i);
                break;
            }
        }

        if (foundIndex == -1) {
            cout << "No active booking record found for Room " << roomNum << ".\n";
            room->booked = false;
            saveData();
            return;
        }

        const Booking& b = bookings[foundIndex];
        double totalBill = b.nights * room->pricePerNight;

        cout << "\n==============================\n";
        cout << "          HOTEL BILL          \n";
        cout << "==============================\n";
        cout << "Guest Name   : " << b.guestName << "\n";
        cout << "Phone        : " << b.phone << "\n";
        cout << "Room Number  : " << b.roomNumber << " (" << room->type << ")\n";
        cout << "Check-in Date: " << b.checkInDate << "\n";
        cout << "Nights       : " << b.nights << "\n";
        cout << "Rate/Night   : " << fixed << setprecision(2) << room->pricePerNight << "\n";
        cout << "Total Bill   : " << fixed << setprecision(2) << totalBill << "\n";
        cout << "==============================\n";

        bookings.erase(bookings.begin() + foundIndex);
        room->booked = false;
        saveData();
    }

    void listBookings() const {
        cout << "\n--- Current Bookings ---\n";
        if (bookings.empty()) {
            cout << "No active bookings.\n";
            return;
        }
        for (const auto& b : bookings) {
            cout << "Room " << b.roomNumber
                 << " | Guest: " << b.guestName
                 << " | Phone: " << b.phone
                 << " | Check-in: " << b.checkInDate
                 << " | Nights: " << b.nights << "\n";
        }
    }
};

int main() {
    HotelSystem hotel;
    int choice;

    while (true) {
        cout << "\n1. Show Free Rooms\n";
        cout << "2. Book a Room\n";
        cout << "3. Check Out and Bill\n";
        cout << "4. List Current Bookings\n";
        cout << "5. Exit\n";
        cout << "Enter choice: ";

        if (!(cin >> choice)) {
            clearInput();
            cout << "Please enter a valid number (1-5).\n";
            continue;
        }
        clearInput();

        switch (choice) {
            case 1: hotel.showFreeRooms(); break;
            case 2: hotel.bookRoom(); break;
            case 3: hotel.checkOutAndBill(); break;
            case 4: hotel.listBookings(); break;
            case 5:
                cout << "Exiting...\n";
                return 0;
            default:
                cout << "Invalid choice. Please select 1 to 5.\n";
        }
    }
}
