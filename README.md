stock_prices = {
    "AAPL": 180,
    "TSLA": 250,
    "GOOGL": 150,
    "MSFT": 400,
    "AMZN": 200
}

total_investment = 0

print("Welcome to Stock Portfolio Tracker")

n = int(input("Enter number of stocks: "))

portfolio = []

for i in range(n):

    stock_name = input("Enter stock name: ").upper()

    if stock_name in stock_prices:

        quantity = int(input("Enter quantity: "))

        if quantity <= 0:
            print("Enter a valid quantity!")
            continue

        price = stock_prices[stock_name]

        investment = price * quantity

        total_investment += investment

        portfolio.append(
            (stock_name, quantity, price, investment)
        )

        print("Investment:", investment)

    else:
        print("Stock not found!")

print("\n----- Portfolio Summary -----")

for stock in portfolio:
    print("Stock:", stock[0])
    print("Quantity:", stock[1])
    print("Price:", stock[2])
    print("Investment:", stock[3])

print("\nTotal Investment:", total_investment)

with open("portfolio.txt", "w") as file:

    for stock in portfolio:
        file.write(str(stock) + "\n")

    file.write("Total Investment: " + str(total_investment))

print("Portfolio saved successfully!")
