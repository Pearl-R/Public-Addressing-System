# Public-Addressing-System
A simple yet effective Public Addressing System project designed to broadcast announcements or messages to a wide audience. This project demonstrates how audio output can be managed and controlled for events, public gatherings or emergency notifications. Includes features for message scheduling, volume control, and clear sound output.
# public_addressing_system.py
# Simple Public Addressing System using Python

import pyttsx3

def announce(message):
    engine = pyttsx3.init()
    engine.setProperty('rate', 150)  # Speed of speech
    engine.setProperty('volume', 1)  # Max volume
    engine.say(message)
    engine.runAndWait()

if __name__ == "__main__":
    print("=== Public Addressing System ===")
    text = input("Enter your announcement: ")
    announce(text)
    print("Announcement delivered successfully!")
