# Lab-5
TASK 1 :Time Calculator
Solution:
#include <iostream>
using namespace std;

int main() {
    double seconds;
    cout << "Enter the number of seconds: ";
    cin >> seconds;
    if (seconds >= 86400) {
        double days = seconds / 86400;
        cout << "That is approximately " << days << " days." << endl;
    }
    else if (seconds >= 3600) { 
        double hours = seconds / 3600;
        cout << "That is approximately " << hours << " hours." << endl;
    }
    else if (seconds >= 60) { 
        double minutes = seconds / 60;
        cout << "That is approximately " << minutes << " minutes." << endl;
    }
    else {
        cout << "That is " << seconds << " seconds." << endl;
    }

    return 0;
}
TASK 2 :Color Mixer (nested loop)
 Solution:
#include <iostream>
#include <string>
using namespace std;

int main() {
    string color1, color2;

    cout << "Enter the first primary color (red, blue, yellow): ";
    cin >> color1;

    cout << "Enter the second primary color (red, blue, yellow): ";
    cin >> color2;

    if ((color1 == "red" || color1 == "blue" || color1 == "yellow") &&
        (color2 == "red" || color2 == "blue" || color2 == "yellow")) {
        
        if (color1 == color2) {
            cout << "You entered the same colors! The result is " << color1 << "." << endl;
        } 
        else if (color1 == "red") {
            if (color2 == "blue")
                cout << "When you mix red and blue, you get purple." << endl;
            else if (color2 == "yellow")
                cout << "When you mix red and yellow, you get orange." << endl;
        } 
        else if (color1 == "blue") {
            if (color2 == "red")
                cout << "When you mix blue and red, you get purple." << endl;
            else if (color2 == "yellow")
                cout << "When you mix blue and yellow, you get green." << endl;
        } 
        else if (color1 == "yellow") {
            if (color2 == "red")
                cout << "When you mix yellow and red, you get orange." << endl;
            else if (color2 == "blue")
                cout << "When you mix yellow and blue, you get green." << endl;
        }
    } 
    else {
        cout << "Error: You must enter only primary colors (red, blue, yellow)." << endl;
    }

    return 0;
}
TASK 3 :Middle of Three Numbers (if else if)
Solution:
#include <iostream>
using namespace std;

int main() {
    int num1, num2, num3, middle;

    cout << "Enter three numbers: ";
    cin >> num1 >> num2 >> num3;
    if ((num1 > num2 && num1 < num3) || (num1 < num2 && num1 > num3))
        middle = num1;
    else if ((num2 > num1 && num2 < num3) || (num2 < num1 && num2 > num3))
        middle = num2;
    else
        middle = num3;

    cout << "The middle number is: " << middle << endl;

    return 0;
}
TASK 4:Days in a Month (both if else if and nested if)
(IF ELSE IF )



#include <iostream>
using namespace std;

int main() {
    int month, year;
    cout << "Enter a month (1–12): ";
    cin >> month;
    cout << "Enter a year: ";
    cin >> year;

    int days;

    if (month == 1 || month == 3 || month == 5 || month == 7 ||
        month == 8 || month == 10 || month == 12) {
        days = 31;
    }
    else if (month == 4 || month == 6 || month == 9 || month == 11) {
        days = 30;
    }
    else if (month == 2) {
        if ((year % 100 == 0 && year % 400 == 0) || (year % 100 != 0 && year % 4 == 0))
            days = 29;
        else
            days = 28;
    }
    else {
        cout << "Invalid month!" << endl;
        return 0;
    }

    cout << days << " days" << endl;
    return 0;
}


(NESTED IF)

 

#include <iostream>
using namespace std;

int main() {
    int month, year;
    cout << "Enter a month (1–12): ";
    cin >> month;
    cout << "Enter a year: ";
    cin >> year;

    int days;

    if (month >= 1 && month <= 12) {
        if (month == 1 || month == 3 || month == 5 || month == 7 ||
            month == 8 || month == 10 || month == 12) {
            days = 31;
        }
        else {
            if (month == 4 || month == 6 || month == 9 || month == 11) {
                days = 30;
            }
            else { 
                if (year % 100 == 0) {
                    if (year % 400 == 0)
                        days = 29;
                    else
                        days = 28;
                } 
                else {
                    if (year % 4 == 0)
                        days = 29;
                    else
                        days = 28;
                }
            }
        }

        cout << days << " days" << endl;
    }
    else {
        cout << "Invalid month!" << endl;
    }

    return 0;
}
TASK 5: Math Tutor
Solution:
Code here

#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main() {
    srand(time(0));
    int num1 = rand() % 500;
    int num2 = rand() % 500;



#include <iostream>
#include <cstdlib>
#include <ctime>
using namespace std;

int main() {
    srand(time(0));
    int num1 = rand() % 500;
    int num2 = rand() % 500;

    int userAnswer, correctAnswer;

    cout << "   " << num1 << endl;
    cout << "+  " << num2 << endl;
    cout << "------" << endl;
    cout << "Enter your answer: ";
    cin >> userAnswer;
    correctAnswer = num1 + num2;
    if (userAnswer == correctAnswer) {
        cout << "Congratulations! Your answer is correct!" << endl;
    } else {
        cout << "Sorry, that’s incorrect." << endl;
        cout << "The correct answer is: " << correctAnswer << endl;
    }

    return 0;
}
TASK 6:Software Sales
Solution:
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int units;
    double costPerUnit = 99.0;     // Base price per unit
    double totalCost, discount = 0.0;

    cout << "Enter number of units sold: ";
    cin >> units;

    
    if (units >= 100)
        discount = 0.5;          
    else if (units >= 50)
        discount = 0.4;          
    else if (units >= 20)
        discount = 0.3;          
    else if (units >= 10)
        discount = 0.2;          
    else
        discount = 0.0;          
    totalCost = (units * costPerUnit) * (1 - discount);

    cout << fixed << setprecision(1);
    cout << "Total cost after discount: $" << totalCost << endl;

    return 0;
}
TASK 7 :Book Club Points
Solution:
#include <iostream>
using namespace std;

int main() {
    int books, points;

    cout << "Enter number of books purchased: ";
    cin >> books;

    // Determine points based on books purchased
    if (books == 0)
        points = 0;
    else if (books == 1)
        points = 5;
    else if (books == 2)
        points = 15;
    else if (books == 3)
        points = 30;
    else if (books >= 4)
        points = 60;

    cout << "Points awarded: " << points << endl;

    return 0;
}
TASK 8:Membership Fees
Solution:
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    int age, activities;
    double fee = 0.0;

    cout << "Enter your age: ";
    cin >> age;

    cout << "Enter number of activities attended: ";
    cin >> activities;

    // Determine membership fee based on age group
    if (age < 18) {
        fee = 500 + (activities * 20);
    }
    else if (age <= 50) {
        fee = 1000 + (activities * 30);
    }
    else {
        fee = 700 + (activities * 15);
    }

    cout << fixed << setprecision(2);
    cout << "Total membership fee: $" << fee << endl;

    return 0;
}
TASK 9 :Shipping Charges
Solution:
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    double weight, distance, ratePer500, shippingCost;

    cout << "Enter weight of package (kg): ";
    cin >> weight;

    cout << "Enter distance (miles): ";
    cin >> distance;
    if (weight <= 0 || weight > 20) {
        cout << "Invalid weight. Must be between 0 and 20 kg." << endl;
        return 0;
    }

    if (distance < 10 || distance > 3000) {
        cout << "Invalid distance. Must be between 10 and 3000 miles." << endl;
        return 0;
    }
    if (weight <= 2)
        ratePer500 = 1.10;
    else if (weight <= 6)
        ratePer500 = 2.20;
    else if (weight <= 10)
        ratePer500 = 3.70;
    else
        ratePer500 = 4.80;
    shippingCost = ((distance / 500) * ratePer500);

    cout << fixed << setprecision(1);
    cout << "Shipping cost: $" << shippingCost << endl;

    return 0;
}
TASK 10:Fat Gram Calculator
Solution:
#include <iostream>
#include <iomanip>
using namespace std;

int main() {
    double totalCalories, fatGrams, caloriesFromFat, percentFat;

    cout << "Enter total calories: ";
    cin >> totalCalories;

    cout << "Enter fat grams: ";
    cin >> fatGrams;

    caloriesFromFat = fatGrams * 9;

     if (totalCalories <= 0 || caloriesFromFat > totalCalories) {
        cout << "Invalid input. Calories from fat cannot exceed total calories." << endl;
        return 0;
    }
    percentFat = (caloriesFromFat / totalCalories) * 100;

    cout << "Calories from fat: " << caloriesFromFat << endl;
    cout << "Percentage of calories from fat: " << fixed << setprecision(0) << percentFat << "%" << endl;

    if (percentFat < 30)
        cout << "This food is low in fat." << endl;
    else
        cout << "This food is not low in fat." << endl;

    return 0;
}



























