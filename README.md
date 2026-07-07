import serial
import time
bluetooth = serial.Serial("COM5", 9600)
time.sleep(2)
while True:
    print("\n1. Fan ON")
    print("2. Fan OFF")
    print("3. Exit")
    choice = input("Enter your choice: ")
    if choice == "1":
        bluetooth.write(b'1')
        print("Fan ON")
    elif choice == "2":
        bluetooth.write(b'0')
        print("Fan OFF")
    elif choice == "3":
        bluetooth.close()
        print("Connection Closed")
        break
    else:
        print("Invalid Choice")import serial
import time
bluetooth = serial.Serial("COM5", 9600)
time.sleep(2)
while True:
    print("\n1. Fan ON")
    print("2. Fan OFF")
    print("3. Exit")
    choice = input("Enter your choice: ")
    if choice == "1":
        bluetooth.write(b'1')
        print("Fan ON")
    elif choice == "2":
        bluetooth.write(b'0')
        print("Fan OFF")
    elif choice == "3":
        bluetooth.close()
        print("Connection Closed")
        break
    else:
        print("Invalid Choice")
