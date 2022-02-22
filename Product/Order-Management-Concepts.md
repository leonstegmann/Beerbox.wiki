# Concepts of Orders

## Initial Situation

Incoming orders are naturally chronologically listed. In order to increase efficiency the goal is to list the orders by area before sending the command to the printer. This saves the runner time when distributing the orders on a tray.


# Ideas

## Parameter 1 : gathering by Timer

To solve this, one option is to use a timer after which the received orders can be sorted and then printed out. An estimated timer value of 30 seconds to 1 minute would probably increase efficiency without interrupting the workflow.
The timer could be either referring to one area of the tables or one specific table.
It could be triggered regularly after a certain time interval or after the firstorder of a table or a table area has been send.

## Parameter 2 : gathering by Item-counter

The algorithm should also include the maximun that a tray can handle. With this information a  timer can be aborted and the orders can be send to the printer immediatly if a certain amount of Items has been achieved.
Important is that this parameter should only be secondary, as the worst case scenario would be only a small amout of people in the bar, ordering not enough items to fill a tray.

## Method 1 : Sorting by Table

After having gathered orders, the most intuitive idea is to sort these by table number.

## Method 2 : Sorting by Area

The next step would be not only to sort orders by tables but also by tables standing close by.
This leads to the idea of areas, in which the tables can be classified in (for example 4 areas at a total of 20 tables).
Important to mention is that this Method would require a flexibel graphical display of the tables or at least a specific order in which the tables are always placed (for example tables 1 to 5 close together,...).
Additionally the areas could be assigned to one each runner.

## Method 3 : Sorting by Staff or Item-type

As when it comes to efficiency, every empolyee has his own specific workstation. It would therefor be possible to sort orders by workstation or items themselves for a faster procedure.
But overall this is most likely not as beneficial as the previuous methods.

## The Printout

The printout has to be printed out automatically for time saving purposes.
It should contain the Items ordered, the table number and the time the order was made.
An additional idea is to display orders on the tablet immediatly but print them out later as described in the previous Methods.
