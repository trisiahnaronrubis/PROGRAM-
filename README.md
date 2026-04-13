import time
import sys


def slow_type(text):
    
    for char in text:
        sys.stdout.write(char)
        sys.stdout.flush()
        time.sleep(0.02)
    print()

def validate_input(prompt, options):
  
    while True:
        user_input = input(prompt).upper().strip()
        if user_input in options:
            return user_input
        print(f"❌ Invalid choice! Please type one of these: {', '.join(options)}")

def show_pantry(items):
    
    print("\n--- INGREDIENT CHECK ---")
    for item in items:
        print(f"• {item}")
    print("------------------------\n")

def start_kitchen():
    # Prominently printed Title Screen
    print("========================================")
    print("       HELL'S KITCHEN: PYTHON EDITION   ")
    print("========================================")
    
    pantry = ["Fresh Pasta", "Garlic", "Olive Oil", "Secret Spice"]
    
    slow_type("The lunch rush is starting. The Head Chef glares at you.")
    slow_type("Chef: 'You! Don't just stand there. Check your station!'")
    show_pantry(pantry)

    # CHOICE 1: The Dish Choice
    slow_type("A VIP customer just ordered. What are you making?")
    print("A: Signature Aglio e Olio")
    print("B: Experimental Spicy Carbonara")
    
    dish = validate_input("Select Dish (A/B): ", ['A', 'B'])

    if dish == 'A':
        path_aglio_e_olio()
    else:
        path_carbonara()

def path_aglio_e_olio():
    slow_type("\nAclassic choice. You start boiling the water.")
    
    slow_type("The garlic is browning quickly! What do you do?")
    print("A: Toss the pasta in immediately.")
    print("B: Wait 10 more seconds for more flavor.")
    
    action = validate_input("Action (A/B): ", ['A', 'B'])

    if action == 'A':
        slow_type("\nPerfect timing! The garlic is golden and fragrant.")
        # CHOICE 3: The Final Touch
        slow_type("The plate is ready. Do you add the Secret Spice?")
        print("A: Yes, let's take a risk!")
        print("B: No, keep it traditional.")
        
        final = validate_input("Decision (A/B): ", ['A', 'B'])
        if final == 'A':
            ending_victory()
        else:
            ending_neutral()
    else:
        slow_type("\nOh no! The garlic burnt. The sauce tastes like charcoal.")
        ending_defeat()

def path_carbonara():
    slow_type("\nYou decided to experiment. Bold move.")
    
    slow_type("How do you temper the eggs for the sauce?")
    print("A: Whisk them slowly with pasta water.")
    print("B: Pour them directly into the hot pan.")
    
    technique = validate_input("Technique (A/B): ", ['A', 'B'])

    if technique == 'A':
        slow_type("\nThe sauce is creamy and rich. Chef looks impressed.")
        
        print("A: Garnish with fresh parsley.")
        print("B: Just serve it as is.")
        
        presentation = validate_input("Style (A/B): ", ['A', 'B'])
        if presentation == 'A':
            ending_victory()
        else:
            ending_neutral()
    else:
        slow_type("\nYou made scrambled eggs, not Carbonara. It's a disaster!")
        ending_defeat()
def ending_victory():
    print("\n🌟 [ENDING: FIVE STARS] 🌟")
    slow_type("The customer loved it! You've been promoted to Sous Chef.")

def ending_neutral():
    print("\n😐 [ENDING: THREE STARS] 😐")
    slow_type("It was a solid meal. You survive another day in the kitchen.")

def ending_defeat():
    print("\n🔥 [ENDING: FIRED] 🔥")
    slow_type("Chef: 'IT'S BURNT! GET OUT OF MY KITCHEN!'")
    
play_again = True
while play_again:
    start_kitchen()
    
    again = input("\nStart a new shift? (Y/N): ").upper().strip()
    if again != 'Y':
        play_again = False
        print("Thanks for playing! Stay sharp in the kitchen.")
