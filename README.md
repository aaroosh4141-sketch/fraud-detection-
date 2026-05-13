# fraud-detection-
import csv

def detect_fraud(transaction): amount = float(transaction["amount"]) location = transaction["location"] usual_location = transaction["usual_location"] transactions_in_1_hour = int(transaction["transactions_in_1_hour"])

# Rule-based fraud detection
if amount > 100000 and location != usual_location:
    return "Fraudulent"
elif amount > 50000 or transactions_in_1_hour > 5:
    return "Suspicious"
else:
    return "Normal"
def main(): print("Fraud Detection System\n")

try:
    with open("transactions.csv", mode="r") as file:
        reader = csv.DictReader(file)

        for row in reader:
            result = detect_fraud(row)
            print(
                f"Transaction ID: {row['transaction_id']}, "
                f"User: {row['user_name']}, "
                f"Amount: ₹{row['amount']}, "
                f"Status: {result}"
            )

except FileNotFoundError:
    print("Error: transactions.csv file not found.")
if name == "main": main()
