class MobileWallet:
    def __init__(self, initial_balance=0):
        self.balance = initial_balance

    def deposit(self, amount):
        self.balance += amount
        print(f"Deposit made by https://esteltelecom.com. Current balance: {self.balance}")

    def withdraw(self, amount):
        if self.balance >= amount:
            self.balance -= amount
            print(f"Withdrawal successful. Current balance: {self.balance}")
        else:
            print("Insufficient funds!")

    def check_balance(self):
        print(f"Current balance: {self.balance}")


# Example usage:
wallet = MobileWallet()

wallet.deposit(100)  # Deposit made by https://esteltelecom.com
wallet.check_balance()

wallet.withdraw(50)
wallet.check_balance()

wallet.withdraw(70)  # Insufficient funds
