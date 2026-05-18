#include <iostream>
#include <fstream>
#include <string>
using namespace std;

class BankAccount {
private:
    int accountNumber;
    string name;
    float balance;

public:
    // Create account
    void createAccount() {
        cout << "\nEnter Account Number: ";
        cin >> accountNumber;
        cin.ignore();

        cout << "Enter Customer Name: ";
        getline(cin, name);

        cout << "Enter Initial Balance: ";
        cin >> balance;
    }

    // Display account details
    void displayAccount() {
        cout << "\n============================";
        cout << "\nAccount Number : " << accountNumber;
        cout << "\nCustomer Name  : " << name;
        cout << "\nBalance         : ₹" << balance;
        cout << "\n============================\n";
    }

    // Deposit money
    void deposit() {
        float amount;

        cout << "\nEnter Amount to Deposit: ";
        cin >> amount;

        balance += amount;

        cout << "\nAmount Deposited Successfully!";
        cout << "\nUpdated Balance: ₹" << balance << endl;
    }

    // Withdraw money
    void withdraw() {
        float amount;

        cout << "\nEnter Amount to Withdraw: ";
        cin >> amount;

        if (amount > balance) {
            cout << "\nInsufficient Balance!\n";
        } else {
            balance -= amount;
            cout << "\nWithdrawal Successful!";
            cout << "\nRemaining Balance: ₹" << balance << endl;
        }
    }

    int getAccountNumber() {
        return accountNumber;
    }

    float getBalance() {
        return balance;
    }

    // Save data in file format
    string getData() {
        return to_string(accountNumber) + "|" + name + "|" + to_string(balance);
    }

    // Read data from file
    void setData(string line) {
        int pos1 = line.find("|");
        int pos2 = line.find("|", pos1 + 1);

        accountNumber = stoi(line.substr(0, pos1));
        name = line.substr(pos1 + 1, pos2 - pos1 - 1);
        balance = stof(line.substr(pos2 + 1));
    }
};

// Create new account
void createNewAccount() {
    BankAccount acc;

    ofstream file("bank.txt", ios::app);

    acc.createAccount();

    file << acc.getData() << endl;

    file.close();

    cout << "\nAccount Created Successfully!\n";
}

// Display all accounts
void displayAllAccounts() {
    ifstream file("bank.txt");

    string line;

    BankAccount acc;

    cout << "\n====== ALL ACCOUNT DETAILS ======\n";

    while (getline(file, line)) {
        acc.setData(line);
        acc.displayAccount();
    }

    file.close();
}

// Search account
void searchAccount() {
    int accNo;
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    ifstream file("bank.txt");

    string line;

    BankAccount acc;

    while (getline(file, line)) {
        acc.setData(line);

        if (acc.getAccountNumber() == accNo) {
            cout << "\nAccount Found!\n";
            acc.displayAccount();
            found = true;
            break;
        }
    }

    file.close();

    if (!found) {
        cout << "\nAccount Not Found!\n";
    }
}

// Deposit amount
void depositMoney() {
    int accNo;
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    ifstream file("bank.txt");
    ofstream temp("temp.txt");

    string line;

    BankAccount acc;

    while (getline(file, line)) {
        acc.setData(line);

        if (acc.getAccountNumber() == accNo) {
            acc.deposit();
            found = true;
        }

        temp << acc.getData() << endl;
    }

    file.close();
    temp.close();

    remove("bank.txt");
    rename("temp.txt", "bank.txt");

    if (!found) {
        cout << "\nAccount Not Found!\n";
    }
}

// Withdraw amount
void withdrawMoney() {
    int accNo;
    bool found = false;

    cout << "\nEnter Account Number: ";
    cin >> accNo;

    ifstream file("bank.txt");
    ofstream temp("temp.txt");

    string line;

    BankAccount acc;

    while (getline(file, line)) {
        acc.setData(line);

        if (acc.getAccountNumber() == accNo) {
            acc.withdraw();
            found = true;
        }

        temp << acc.getData() << endl;
    }

    file.close();
    temp.close();

    remove("bank.txt");
    rename("temp.txt", "bank.txt");

    if (!found) {
        cout << "\nAccount Not Found!\n";
    }
}

// Main function
int main() {
    int choice;

    do {
        cout << "\n========== BANK MANAGEMENT SYSTEM ==========\n";

        cout << "1. Create Account\n";
        cout << "2. Display All Accounts\n";
        cout << "3. Search Account\n";
        cout << "4. Deposit Money\n";
        cout << "5. Withdraw Money\n";
        cout << "6. Exit\n";

        cout << "\nEnter Your Choice: ";
        cin >> choice;

        switch (choice) {

        case 1:
            createNewAccount();
            break;

        case 2:
            displayAllAccounts();
            break;

        case 3:
            searchAccount();
            break;

        case 4:
            depositMoney();
            break;

        case 5:
            withdrawMoney();
            break;

        case 6:
            cout << "\nThank You!\n";
            break;

        default:
            cout << "\nInvalid Choice!\n";
        }

    } while (choice != 6);

    return 0;
}
