# def-function
def welcome_user(name, role="Guest"):
    return f"Welcome, {name}! Your role is: {role}"

# Using the default role
print(welcome_user("Bob"))  
# Output: Welcome, Bob! Your role is: Guest

# Overriding the default role
print(welcome_user("Charlie", "Admin"))  
# Output: Welcome, Charlie! Your role is: Admin
