# PASSWORD-STRENGTH-CHEKER
A simple cybersecurity project developed using C programming to check password strength. It analyzes password length, uppercase and lowercase letters, numbers, and special characters to classify passwords as Weak, Medium, or Strong. This project demonstrates basic C programming concepts and promotes password security awareness.

# 🔐 Password Strength Checker in C

A beginner-friendly cybersecurity project built using C programming to evaluate password strength.

## 🚀 Features
- Password length validation
- Uppercase and lowercase detection
- Number identification
- Special character detection
- Weak, Medium and Strong classification

## 🛠️ Technologies
- C Programming
- GCC Compiler
- Standard C Libraries

## 💻 Complete Source Code

```c
#include <stdio.h>
#include <string.h>
#include <ctype.h>

int main() {
    char password[100];
    int upper = 0, lower = 0;
    int digit = 0, special = 0;
    int score = 0;

    printf("================================\n");
    printf("   PASSWORD STRENGTH CHECKER\n");
    printf("================================\n");

    printf("Enter password: ");

    if (scanf("%99s", password) != 1) {
        printf("Invalid input!\n");
        return 1;
    }

    int length = strlen(password);

    if (length >= 8)
        score++;

    for (int i = 0; password[i] != '\0'; i++) {
        unsigned char ch = (unsigned char)password[i];

        if (isupper(ch))
            upper = 1;
        else if (islower(ch))
            lower = 1;
        else if (isdigit(ch))
            digit = 1;
        else
            special = 1;
    }

    score += upper + lower + digit + special;

    printf("\n---------- RESULTS ----------\n");
    printf("Length: %d\n", length);
    printf("Uppercase: %s\n", upper ? "YES" : "NO");
    printf("Lowercase: %s\n", lower ? "YES" : "NO");
    printf("Numbers: %s\n", digit ? "YES" : "NO");
    printf("Special Characters: %s\n", special ? "YES" : "NO");

    printf("\nPassword Strength: ");

    if (score <= 2)
        printf("WEAK\n");
    else if (score <= 4)
        printf("MEDIUM\n");
    else
        printf("STRONG\n");

    printf("-----------------------------\n");

    return 0;
}
```

## ▶️ How to Run

Compile:
```bash
gcc password_checker.c -o password_checker
```

Run on Windows:
```bash
password_checker.exe
```

## 📌 Sample Output

```text
PASSWORD STRENGTH CHECKER

Enter password: Hello123!

Length: 9
Uppercase: YES
Lowercase: YES
Numbers: YES
Special Characters: YES

Password Strength: STRONG
```

## 🎯 Objective

To understand basic cybersecurity concepts
and improve C programming skills.

## 👨‍💻 Author

**Hashvanth Kumar**

## 📜 License

MIT License
  
