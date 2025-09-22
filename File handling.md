```python
with open("output.txt", "w") as file: file.write("Hello, Python!")
```


```python
try:
    with open("nonexistent.txt", "r") as file:
        data = file.read()
except FileNotFoundError:
    print("File not found. Please check the filename.")
```

    File not found. Please check the filename.
    


```python
# Creating an input.txt file, read, use count, convert all text to uppercase and new file to output,txt
with open("input.txt", "w") as file:
    file.write("I am Mathematics and Computer Science student.\n")
    file.write("I study a JKUAT Main Campus, Juja.\n")
    file.write("I love Python and am glad a studying it.\n")
    file.write("Much appreciation to PLP for bringing this practical course online.\n")
    file.write("I am so thrilled and i can't wait to be certified.\n")
with open("input.txt", "r") as file:
    content = file.read()
words = content.split()
word_count = len(words)
uppercase_content = content.upper()
with open("output.txt", "w") as file:
    file.write("PROCESSED TEXT:\n")
    file.write(uppercase_content)
    file.write("\n")
    file.write(f"WORD COUNT: {word_count}\n")
print("File 'output.txt' created successfully with processed content and word count.")

```

    File 'output.txt' created successfully with processed content and word count.
    


```python

```
