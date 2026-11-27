Practical 13
import threading
import time

def task1():
    for i in range(1, 6):
        print("Task 1:", i)
        time.sleep(1)

def task2():
    for i in range(1, 6):
        print("Task 2:", i)
        time.sleep(1)

t1 = threading.Thread(target=task1)
t2 = threading.Thread(target=task2)

t1.start()
t2.start()

t1.join()
t2.join()

print("Both tasks completed")
Practical 14
import logging

logging.basicConfig(
    level=logging.DEBUG,
    format='%(levelname)s: %(message)s'
)

logging.debug("This is a debug message")
logging.info("Program started successfully")
logging.warning("This is a warning message")
logging.error("An error occurred")
logging.critical("This is a critical message")
Practical 15
import gc

class Demo:
    def __init__(self, name):
        self.name = name

    def __del__(self):
        print(self.name, "object deleted")

# Create objects
obj1 = Demo("Object 1")
obj2 = Demo("Object 2")

print("Objects created")

# Delete objects
del obj1
del obj2

print("Garbage collection started")

# Manual garbage collection
collected = gc.collect()

print("Garbage collected:", collected)
