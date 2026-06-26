print("Simple Chatbot")
print("Type 'bye' to exit")

while True:
    user = input("You: ").lower()

    if user == "hi" or user == "hello":
        print("Bot: Hi! Nice to meet you.")
    elif user == "how are you":
        print("Bot: I am doing well. Thanks for asking!")
    elif user == "what is your name":
        print("Bot: I am a simple chatbot.")
    elif user == "bye":
        print("Bot: See you later!")
        break
    else:
        print("Bot: Sorry, I don't know that.")

