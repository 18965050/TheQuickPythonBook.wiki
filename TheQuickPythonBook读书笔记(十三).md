## Regex

```
import re
regexp = re.compile("hello")
count = 0
file = open("textfile", 'r')
for line in file.readlines():
    if regexp.search(line):
        count = count + 1
file.close()
print(count)
```

### raw string
Python中, raw string是指r或R为前缀的string. raw string不会对字符串中的特殊字符(\t, \n等)进行处理. 比如:
```
r"Hello"
r"""\tTo be\n\tor not to be"""
r'Goodbye'
r'''12345'''
```

上述例子中,除了第二个, 其余raw string都和普通string一致. 