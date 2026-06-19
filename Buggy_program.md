part !
bug 1
python test_center.py
File "C:\Users\ed121\documents\pyfun\src\test_center.py", line 4
def calculate_stats(numbers)
^
SyntaxError: expected ':'

fix:
Added : at the end of the def no ai help needed

Bug 2
File "C:\Users\ed121\documents\pyfun\src\test_center.py", line 25, in <module>
print(f"Average: {result[average]}")
^^^^^^^
NameError: name 'average' is not defined

fix:
added '' print(f"Average: {result['average']}") linked with the returen dict values no ai help need

bug 3
on line 11
syntaxError: expected ':'

fix
add : to the end of the if statment if num > average: no ai help

bug 4
File "C:\Users\ed121\documents\pyfun\src\test_center.py", line 22, in <module>
result = calculate_stats(scores)
File "C:\Users\ed121\documents\pyfun\src\test_center.py", line 5, in calculate_stats
total = sum(numbers)
TypeError: unsupported operand type(s) for +: 'int' and 'str'

Fix:
the score 70 in the list was made into a string instead of a int. removed "" around the 70 no ai help needed

final slution after fix:
Total: 601
Average: 85.85714285714286(added :.1f cleaner )
Above average: 4 scores

Part 2 Ai assistence

Using inventory assignment:
First question :
How can I make this code more Pythonic?"
The first suggestion it made was, to replace my .items with .values, and I asked why .values was it's  choice over .items "If your goal is to display the entire inventory summary, then using .values() is perfect because you're interested in the product information, not necessarily the UPC keys."
I wrote back the upc is important because it allows the user to update and mute the list.
then it gave me a better verison of .items that i did implment. Instead of having the upc in the desc section. It added a new line and in the line that diplayed upc at the top for clear user interfacing.
simple change helped make things more clear and the code did work it went from for keys, inv in inventory to what is  below.
for upc, item in inventory.items():
    print(f"\nUPC: {upc}")
    print(f"Description: {item['desc']}")
    print(f"Company: {item['Company']}")
    print(f"Price: ${item['Price']:.2f}")
    print(f"Quantity: {item['Quantity']}")


second question:
"What edge cases am I not handling?"
when this was prompted. It did notice I did not have a value error except in my user selection to deal with none numbers. 
this is what it suggested 
try:
    new_qty = int(input("Enter new quantity: "))
except ValueError:
    print("Please enter a whole number.")
    
This is valid code and it defaitly is an issue however, the reply was missing the rest of the code that I do have already.
      inv_sear["Quantity"] = new_qty
      print(f"{new_qty}added/removed from stock")
I had a feeling that it was going to crash if I just inscerted the try block where it had said based on past exp. I know that the except has to go at the end of the block statement. sure enough it did crach but, with just a little ajustment the code worked.
if inv_sear:
    try:
      new_qty = int(input("Enter new quantity or, enter 0 : "))
      inv_sear["Quantity"] = new_qty
      print(f"{new_qty}added/removed from stock")
    except ValueError:
      print("please enter a whole number") 
as for edge cases it actually had some good ideas
Duplicate products

Right now nothing prevents adding another item with the same UPC if you later implement an "add product" feature.
Inventory becomes empty

Suppose all products are removed later:
Low-stock output formatting
Negative quantities
would like to explore these later to make a better version of inventory.py

question 3
Are there any security or reliability concerns?"

one of its concerns was in the nagitive numbers in the inv.

if inv_sear:
    try:
      new_qty = int(input("Enter new quantity or, enter 0 : "))
      inv_sear["Quantity"] = new_qty
      print(f"{new_qty}added/removed from stock")
    except ValueError:
      print("please enter a whole number"
It mentioned this twice fix we will. Its a simple bit of code using an if statemnt and a else it not complicated it will work however, it forgot that we modified that block using a try except. if I copy and past ill undo the work we just fixed from question 2

if new_qty < 0:
    print("Quantity cannot be negative.")
 else:
          inv_sear["Quantity"] = new_qty
      print(f"{new_qty}added/removed from stock")
It is also concered that my data is not being saved to a csv or json file
      it had some interesting things about security though 
      No code injection risk eval(), exec()
     Denial-of-service via huge input 
     No authentication user accounts, permissions, and audit logs.