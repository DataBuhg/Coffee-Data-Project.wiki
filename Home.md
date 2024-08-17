Welcome to the Coffee-Data-Project wiki!

Data used for the project:
[coffeesales.csv](https://github.com/user-attachments/files/16646571/coffeesales.csv)

In this project, I used PSQL to explore the data and query for the information needed to create the visualizations. I later used Python Seaborn and matplotlib library for visualizations.

The first thing I did was use Python to create and upload the table to PSQL with the code provided below (The reason I coded this part is to show the real process of having to upload data multiple times to the database if it were a large coffee company).

The code for the data upload to PSQL:

import pandas as pd
import psycopg2 as psy2

def psql_upload(file_path):
    df = file_path
    conn = psy2.connect(
        dbname= "leonupshaw",
        user= "leonupshaw",
        password= "",
        host= "localhost",
        port="5432"
    )
    cur = conn.cursor()

    createTable ="""
        CREATE TABLE IF NOT EXISTS coffee_sales(
            date DATE,
            cash_type TEXT,
            card VARCHAR,
            money NUMERIC,
            coffee_name TEXT
    )"""

    cur.execute(createTable)

    with open(df, 'r') as f:
        cur.copy_expert("COPY coffee_sales FROM STDIN WITH CSV HEADER", f)
    conn.commit()
    cur.close()
    conn.close()
    print("Uploaded to PSQL successfully") 

After Uploading the data I explored it, you can see the query in the files uploaded to look at the process, but here I will put the queries used in the visualizations:

-- Comparing amount sold with revenue gained by that product **
select total_coffees_sold.coffee_name, number_coffee_sold, total_rev
from total_coffees_sold
inner join coffee_sold_totalrevenue
on total_coffees_sold.coffee_name = coffee_sold_totalrevenue.coffee_name;

-- Total Revenue By Payment Type **

select cash_type, sum(money) as TotalRev_PaymentType
from coffee_sales
group by cash_type
order by TotalRev_PaymentType desc;

-- High-revenue days
select date, total_rev_per_day from(
select date, coffee_name, SUM(SUM(money)) OVER (PARTITION BY date) AS total_rev_per_day
from coffee_sales
group by date, coffee_name)
group by date, total_rev_per_day
order by total_rev_per_day desc;

I ran these queries, created a CSV from them, and uploaded the data to Python. Here is the code used to create the visualizations:

import pandas as pd
import seaborn as sns
import matplotlib.pyplot as plt
import matplotlib

# Coffee sold by type of coffee
df = pd.read_csv("/Users/leonupshaw/Desktop/Coffee_Data/Coffe's Sold By Coffee Name - Sheet1.csv")
# Revenue by dates
df2 = pd.read_csv("/Users/leonupshaw/Desktop/Coffee_Data/Payment Dates by Revenue - Sheet1.csv")
# Revenue by payment type
df3 = pd.read_csv("/Users/leonupshaw/Desktop/Coffee_Data/PaymentType_Revenue.csv")

plot = sns.barplot(x=df["Number Coffee's Sold"], y=df["Revenue"], hue=df["Coffee Name "])
plot.set_title("Number of Coffees Sold vs Revenue")
plot.set_xlabel("Number Of Coffee's Sold (USD)")
plot.set_ylabel("Revenue")
plt.savefig('Coffee sold vs Revenue')
plt.show()

This created this visual showing the most bought coffee and the revenue it created in USD:
![Coffee sold vs Revenue](https://github.com/user-attachments/assets/adc9eeab-7f17-42d4-8072-5b540ca535ac)

df2plot = sns.lineplot(x=sampled_df['Date'], y=sampled_df['Total Revenue Per Day'], linestyle='-', linewidth=2)
df2plot.set_title("Revenue Per Day")
df2plot.set_xlabel('Date')
df2plot.set_ylabel('Revenue Per Day')
plt.xticks(rotation=45)
plt.savefig('Revenue Per Day')
plt.show()

# Creating sample data from the original data:
from sklearn.model_selection import train_test_split
sampled_df, _ = train_test_split(Df2, test_size=0.9, random_state=33) 
sampled_df = sampled_df.sort_values(by='Date')

This code created a line chart which shows revenue overtime for the company. In the visual I used sample data from the original data because there were too many dates to fit in one visual.

This created this visual: 
![Revenue Per Day](https://github.com/user-attachments/assets/ac5cbaa1-36f5-4a20-9944-1c0e6b1bf505)

labels = df3['Payment Type']
sizes = df3['Total Revenue']
colors = ['lightcoral', 'lightskyblue']
explode = (0.1, 0)

plt.pie(sizes, explode=explode, labels=labels, colors=colors, autopct='%1.2f%%', shadow=True, startangle=175)
plt.title('Percentage Of Payment Types')
plt.axis('equal')
plt.savefig("Percentage Of Payment Types")
plt.show()

This code created a pie chart showcasing which payment method was most used which created this visual:
![Percentage Of Payment Types](https://github.com/user-attachments/assets/7ca11b8d-02f9-413d-a099-1fcd9575cd7f)




