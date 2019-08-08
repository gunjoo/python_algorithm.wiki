
def fibonacci(n):
    a, b = 0, 1
    for i in range(n):
        b, a = a, a+b
    return a


for i in range(11):
    print(fibonacci(i))