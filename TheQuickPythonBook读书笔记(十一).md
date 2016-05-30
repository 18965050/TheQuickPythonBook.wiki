## Exception

### Python的异常类型
```python
BaseException
	SystemExit
	KeyboardInterrupt
	GeneratorExit
	Exception
		StopIteration
		ArithmeticError
			FloatingPointError
			OverflowError
			ZeroDivisionError
		AssertionError
		AttributeError
		BufferError
		EnvironmentError
			IOError
			OSError
				WindowsError (Windows)
				VMSError (VMS)
		EOFError
		ImportError
		LookupError
			IndexError
			KeyError
		MemoryError
		NameError
			UnboundLocalError
		ReferenceError
		RuntimeError
			NotImplementedError
		SyntaxError
			IndentationError
				TabError
		SystemError
		TypeError
		ValueError
			UnicodeError
				UnicodeDecodeError
				UnicodeEncodeError
				UnicodeTranslateError
		Warning
			DeprecationWarning
			PendingDeprecationWarning
			RuntimeWarning
			SyntaxWarning
			UserWarning
			FutureWarning
			ImportWarning
			UnicodeWarning
			BytesWarningException
```

Python异常抛出: 使用raise
```python
raise exception(arg)
```

异常语法:
```python
try:
	body
except exception_type1 as var1:
	exception_code1
except exception_type2 as var2:	# 不要将子类异常放在父类异常下面
	exception_code2
.
.
.
except:
	default_exception_code
else:
	else_body		# 没异常抛出时执行
finally:
	finally_body
```

### with语句
类似Java7中的try()闭包.

```python
with open(filename) as infile:
	data = infile.read()
```