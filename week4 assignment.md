```python
# A program that reads a file and modifies it to a new file
with open("input.txt", "r") as infile:
    original_content = infile.read()
modified_content = original_content.upper()
with open("output.txt", "w") as outfile:
    outfile.write(modified_content)
print("Modified content written to 'output.txt' successfully.")
```

    Modified content written to 'output.txt' successfully.
    


```python
# Ask the user for a filename and error handling
filename = input("Enter the name of the file to read: ")
try:
    with open(filename, "r") as infile:
        original_content = infile.read()
    modified_content = original_content.upper()
    with open("output.txt", "w") as outfile:
        outfile.write(modified_content)
    print("Modified content written to 'output.txt' successfully.")

except FileNotFoundError:
    print("Error: The file does not exist.")
except PermissionError:
    print("Error: You don't have permission to read this file.")
except Exception as e:
    print(f" An unexpected error occurred: {e}")

```

    Enter the name of the file to read:  c
    

    Error: The file does not exist.
    


```python

```
