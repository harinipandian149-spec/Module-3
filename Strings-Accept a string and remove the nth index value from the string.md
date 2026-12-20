# Module-3
# 🧹 Strings-Remove Nth Index Character from a String

## 🎯 Aim
To write a Python program that accepts a string and removes the character at a specified index.

## 🧠 Algorithm
1. Define a function named `remove` that takes the input string as an argument.
2. Read the index `n` from the user input.
3. Initialize an empty string `a` to store the new string.
4. Iterate over each index of the string using a `for` loop.
5. Check if the current index `i` is not equal to `n`.
6. If `i != n`, append the character at index `i` to string `a`.
7. After the loop, return the modified string `a`.
8. Print the final result.

## 💻 Program

```
def remove(text):
    n = int(input())
    result = ""

    for i in range(len(text)):
        if i != n:
            result += text[i]

    return result


text = input()
print(remove(text))
```

## Output
<img width="1415" height="555" alt="Screenshot 2026-12-20 192125" src="https://github.com/user-attachments/assets/568b82b8-5b86-439f-bc57-b17a33f02bcf" /> 


## Result
We wrote a Python program that accepts a string and removes the character at a specified index.


