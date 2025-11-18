#include <iostream>
#include <cstdlib>  // For rand() and srand()
#include <ctime>    // For time()

using namespace std;

int main() {
    int number, guess, attempts = 0;

    // Initialize random seed
    srand(time(0));

    // Generate random number between 1 and 100
    number = rand() % 100 + 1;

    cout << "=== Number Guessing Game ===\n";
    cout << "I have chosen a number between 1 and 100.\n";
    cout << "Can you guess it?\n";

    // Loop until the user guesses the number
    do {
        cout << "Enter your guess: ";
        cin >> guess;
        attempts++;

        if (guess > number) {
            cout << "Too high! Try again.\n";
        } else if (guess < number) {
            cout << "Too low! Try again.\n";
        } else {
            cout << "Congratulations! You guessed the number in " 
                 << attempts << " attempts.\n";
        }
    } while (guess != number);

    return 0;
}
