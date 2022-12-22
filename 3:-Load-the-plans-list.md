# Set up

The UI provides the capability to build a local cache of all plan links listed at https://brickset.com/exportscripts/instructions. 

## Initial view
The default view on starting up the first time is an empty list:

![image](https://user-images.githubusercontent.com/6630247/209156839-075bd83c-acbc-48ee-8ea7-e5007ddb4ea6.png)

## Load plans list
In order to obtain the list, open the [MANAGE] link:

![Screenshot 2022-12-22 143822](https://user-images.githubusercontent.com/6630247/209157904-5e0c0641-71f5-4c0c-932e-44d8d76b3612.png)

Click on the 'LOAD PLANS FROM SOURCE' link. This will initiate a request for the CSV file (which lists about 17,000 plans) one column of which is a URL to the actual PDF version of the plans. The data is then processed into the MongoDB database. The UI indicates this process by a spinner and appropriate message. WARNING - this takes several minutes to complete [_I might experiment with some indexes on the database to help here_]:

![image](https://user-images.githubusercontent.com/6630247/209161764-e1d6162c-a776-4cd6-b13c-1c9aa4736956.png)

## Load summary
On completion, the UI will indicate success, and the table will reload to show a summary of the data collected:

![image](https://user-images.githubusercontent.com/6630247/209162649-9a6ca1a2-bf35-4cf7-8aa6-aa6e81e9c7bf.png)

Note that this table will update with a new row on each refetch. You shouldn't need to do it that often as the plans list is not updated that often.

### Show the list
Click on the HOME link, and the list will be displayed, defaulting to the 'NOT STORED' filter:

![image](https://user-images.githubusercontent.com/6630247/209163235-86417194-be94-44e4-a33b-7ea6d77cb992.png)
