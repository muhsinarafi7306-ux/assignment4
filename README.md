# assignment4
restrict row=keep row=toprow-500
change date using locale
amount and target columns data type change to fixed decimal
customer column trim ,clean,capitalised
using & to merge column=city&" "&state
profit/amount named =profit margin 
profit status=ifprofit<0 then "loss" elseif profit>0 then"profit" else "break even"
merge order details table toorder list tablewith order id
date to arrange descending order
filter tamil nadu
grouping order details table
*calculate count-orderid
*average amount by category
*total amount by sub_category
build relation ship
*list order table to order details table
*order details table to sales target
