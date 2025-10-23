# Blood-Donation---VacationHours

PROJECT OVERVIEW:
This project implements a blood donation management system with vacation credit tracking. The system consists of three main components: Date utilities, BloodDonation validation, and VacationAccount management.

IMPLEMENTATION DETAILS:

1. DATE UTILITIES (Date.cpp, Date.h):
   - Implemented leap year detection using the standard algorithm (divisible by 4, not by 100 unless also by 400)
   - Created monthLen() function to return correct days per month (28/29 for February, 30 for April/June/September/November, 31 for others)
   - Built toSerial() function to convert dates to serial day numbers for easy date arithmetic
   - Implemented parseISO() to parse "YYYY-MM-DD" format strings into Date structs
   - Created isValid() to validate calendar dates (checking month lengths and leap years)
   - Implemented sameDay() and daysBetween() for date comparisons

2. BLOOD DONATION VALIDATION (BloodDonation.cpp, BloodDonation.h):
   - Created BloodDonation class to store donor information (ID, age, weight, date)
   - Implemented validate() method with comprehensive validation:
     * ID must be exactly 6 digits (using isSixDigits helper function)
     * Age must be between 21 and 65 years inclusive
     * Weight must be between 101.0 and 280.0 pounds inclusive
     * Date must be valid using DateUtil::isValid()
   - Returns appropriate error codes: OK, BAD_ID, BAD_AGE, BAD_WEIGHT, BAD_DATE

3. VACATION ACCOUNT MANAGEMENT (VacationAccount.cpp, VacationAccount.h):
   - Implemented dynamic array management for storing BloodDonation pointers
   - Created ensureCapacity() for dynamic array resizing (doubles capacity when needed)
   - Implemented Rule of Three:
     * Destructor: properly deletes all BloodDonation objects and array
     * Copy constructor: creates deep copies of all stored donations
     * Copy assignment operator: handles self-assignment and deep copying
   - Built add() method with business logic validation:
     * Validates donation using BloodDonation::validate()
     * Ensures ID matches account ID
     * Prevents same-day donations
     * Enforces 180-day minimum interval between donations
     * Awards 4.0 vacation hours per accepted donation
   - Implemented helper methods: clear(), deepCopyFrom(), and accessor methods

TESTING:
Comprehensive test suite in main.cpp covers:
- Date validation edge cases (leap years, invalid dates)
- BloodDonation validation for all error conditions
- VacationAccount business rules and edge cases
- Rule of Three implementation (deep copying verification)
- Memory management and dynamic array functionality

All tests pass successfully with no compiler warnings.

CHALLENGES OVERCOME:
1. Understanding C++ memory management and the Rule of Three
2. Implementing proper deep copying to avoid memory leaks
3. Handling dynamic array resizing efficiently
4. Ensuring comprehensive validation logic
5. Debugging C++ syntax issues (brace initialization, range-based loops)

CONCLUSION:
The project successfully implements a robust blood donation management system with proper memory management, comprehensive validation, and business rule enforcement. All requirements have been met and the code compiles cleanly with no warnings.
