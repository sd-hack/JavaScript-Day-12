# JavaScript-Day-12
<!DOCTYPE html>
<html>
<head>
  <title>Tony’s Café </title>
</head>
<body>
  <h2>Welcome to Tony’s Café</h2>
  <p>Open the console to see the menu (Right Click → Inspect → Console)</p>

  <script>
    // Menu Item Class
    class MenuItem {
      constructor(name, price, emoji) {
        this.name = name;
        this.price = price;
        this.emoji = emoji;
      }

      describe() {
        return `${this.emoji} ${this.name} - ₹${this.price}`;
      }
    }

    // Menu Array
    let menu = [
      new MenuItem("Coffee", 50, ""),
      new MenuItem("Tea", 30, ""),
      new MenuItem("Sandwich", 80, ""),
      new MenuItem("Cake", 100, "")
    ];

    // TASK 1: Show Menu in Console
    console.log("Tony's Café Menu:");
    menu.forEach(item => console.log(item.describe()));

    // Customer Details
    let customerName = prompt("Enter your name:");
    let isReturning = prompt("Are you a returning customer? (yes/no)");

    let orderList = [];
    let totalBill = 0;

    // TASK 2: Ordering Loop
    while (true) {
      let input = prompt("Enter item name to order (or type 'done' to finish):");

      if (input === null || input.toLowerCase() === "done") {
        break;
      }

      let orderedItem = menu.find(
        i => i.name.toLowerCase() === input.toLowerCase()
      );

      if (orderedItem) {
        orderList.push(orderedItem);
        totalBill += orderedItem.price;
        alert(`Added: ${orderedItem.name} - ₹${orderedItem.price}`);
      } else {
        alert(" Item not found. Please choose from the menu.");
      }
    }

    //  TASK 3: Loyalty Discount
    if (isReturning && isReturning.toLowerCase() === "yes") {
      let discount = totalBill * 0.1;
      totalBill -= discount;
      alert(` Loyalty Discount Applied! You saved ₹${discount}`);
    }

    // TASK 4: Improve Receipt
    let receiptText = "Tony’s Café Receipt\n";
    receiptText += "------------------\n";
    receiptText += `Customer: ${customerName}\n\n`;
    receiptText += "Items Ordered:\n";

    orderList.forEach(item => {
      receiptText += `${item.emoji} ${item.name} - ₹${item.price}\n`;
    });

    receiptText += "------------------\n";
    receiptText += `Total Bill: ₹${totalBill}\n`;
    receiptText += "\nThank you for visiting Tony’s Café!\nHave a great day ";

    alert(receiptText);
  </script>
</body>
</html>
