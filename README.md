# Smart India Hackathon Workshop
# Date: 18/11/2026
## Reference Number: 26015225
## Name: J.Prathiksha

## Problem Title
SIH 26033: Multiple intermediaries reduce farmers earnings and increase consumer prices.

## Problem Creater's Organization
Ministry of Consumer Affairs, Food & Public Distribution

## Theme
Agriculture, FoodTech & Rural Development

## Problem Description
Expected Solution: Create a digital marketplace that:

• Connects farmers/FPOs directly with consumers and bulk buyers.
• Provides logistics support.
• Uses AI for demand forecasting and route optimization.

Benefits:

• Better prices for farmers.
• Lower prices for consumers.
• Reduced supply chain inefficiencies.

## Proposed Solution
Remove These Lines
1. Detailed explanation of the proposed solution
2. How it addresses the problem
3. Innovation and uniqueness of the solution

## Technical Approach
products = []
orders = []

def farmer_registration():
    name = input("Enter farmer name: ")
    location = input("Enter farmer location: ")
    print("\nFarmer registered successfully!")
    print("Name:", name)
    print("Location:", location)

def add_product():
    name = input("Enter product name: ")
    price = float(input("Enter price per kg: "))
    quantity = int(input("Enter quantity in kg: "))

    product = {
        "name": name,
        "price": price,
        "quantity": quantity
    }

    products.append(product)
    print("\nProduct added successfully!")

def view_products():
    print("\n--- Available Products ---")

    if not products:
        print("No products available.")
        return

    for i, p in enumerate(products, start=1):
        print(i, p["name"], "- Rs.", p["price"],
              "per kg -", p["quantity"], "kg available")

def place_order():
    view_products()

    if not products:
        return

    choice = int(input("\nEnter product number: "))

    if choice < 1 or choice > len(products):
        print("Invalid product number!")
        return

    product = products[choice - 1]
    quantity = int(input("Enter required quantity: "))

    if quantity <= 0 or quantity > product["quantity"]:
        print("Requested quantity is unavailable!")
        return

    total = quantity * product["price"]
    product["quantity"] -= quantity

    orders.append({
        "product": product["name"],
        "quantity": quantity,
        "total": total
    })

    print("\nOrder placed successfully!")
    print("Product:", product["name"])
    print("Quantity:", quantity, "kg")
    print("Total Amount: Rs.", total)

def main():
    while True:
        print("\n===== FARMCONNECT =====")
        print("1. Farmer Registration")
        print("2. Add Product")
        print("3. View Products")
        print("4. Place Order")
        print("5. Exit")

        choice = input("Enter your choice: ")

        if choice == "1":
            farmer_registration()
        elif choice == "2":
            add_product()
        elif choice == "3":
            view_products()
        elif choice == "4":
            place_order()
        elif choice == "5":
            print("Thank you for using FarmConnect!")
            break
        else:
            print("Invalid choice!")

main()
## Feasibility and Viability
Remove These Lines
1. Analysis of the feasibility of the idea
2. Potential challenges and risks
3. Strategies for overcoming these challenges

## Impact and Benefits
Remove These Lines
1. Potential impact on the target audience
2. Benefits of the solution (social, economic, environmental, etc.)

## Research and References
Remove These Lines
1. Details / Links of the reference and research work
