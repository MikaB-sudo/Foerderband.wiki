# Answers to the Questions We Got for Block 3 in Class

## What happens when you write a closing tag incorrectly, for example, when two tags overlap?

- Almost nothing happens. At most, the formatting may look slightly different.

## Compare this with a C++ compiler when there is an error in the code. What is better and what is more dangerous?

- One advantage is that the browser will still display the content even if there is an error in the code, unlike C++
- One disadvantage is that the browser does not necessarily indicate when something is wrong.

## Which nonsensical order does it still allow? Collect at least two examples.

- It allows the delivery date to be before the order date.
- You can use a number as a name.

## A form can send its data in two ways: using GET or POST. Submit your order using both methods. What do you see in the browser's address bar in each case? Which of the two methods is more suitable for an order containing a name and address, and why?

- WIP
<!-- Can someone add this -->

## What would need to be in place for the data to arrive somewhere? Which attribute in the form determines where the data is sent?

- A back end is still needed, in this case, a database.
- The destination is determined by the action attribute of the form.

## Remember the nonsensical orders from before: Who would have to intercept them if the browser cannot do it?

- The back end needs to check the values it receives.

## Send a name containing an umlaut and a space using GET, for example, "Müller Lüdenscheid". How does it appear in the browser's address bar, and why?

- In the browser's address bar, it is displayed as "Müller+Lüdenscheid".
