This document describes the basic steps of the conflict resolution process built in C3PO. For details, please refer to our paper: Kulmukhametov, Artur, Andreas Rauber, and Christoph Becker. "Improving data quality in large-scale repositories through conflict resolution." International Journal on Digital Libraries, (2021).


Initially, we start with the overview page. Here we see the identification conflict rate of 17% and we want to reduce this number:
![Screenshot 2022-06-23 155333](https://user-images.githubusercontent.com/3777986/175373366-d012eddc-8063-4723-9aa7-9e022bc2f36b.png)


Firstly, we navigate to "Conflicts" tab and select properties of interest: 'format', 'format version' and 'mimetype', then click the button to generate the table. 
![Screenshot 2022-06-23 205118](https://user-images.githubusercontent.com/3777986/175375536-a6586b85-57db-461b-89b9-5295636fac6a.png)

The conflict overview table contains the conflicts which occur in the characterisation results of the selected properties. It looks like this:
![Screenshot 2022-06-23 155505 (2)](https://user-images.githubusercontent.com/3777986/175375820-9730d8ac-a448-484f-b4d5-5ee37033528b.png)
 
Secondly, we select the first conflict from the table (as the largest number of records has this conflict). We navigate to the subset using "Overview" hyperlink. Now we can analyze the subset, try out sampling and find out the root cause of the conflict and how to fix it.

Thirdly, we navigate to "Objects" and open one object of the subset to create a conflict resolution rule. Here, we check out the boxes in column "Rule Trigger" for those characterisation results, which will be used as rule trigger. Then we checkout the boxes of the values which we want to remove. By removing such values we achieve a conflict resolution. At the bottom of the page we give our rule a name and save it (or execute immediately).
![Screenshot 2022-06-23 160234](https://user-images.githubusercontent.com/3777986/175379546-41f2c7c0-f01a-45f3-b8ca-5c31b136a84c.png)

Finally, we navigate to "Conflicts" tab again. We find our conflict resolution rule in the table. We select the rule and execute conflict resolution by clicking the button. A pop-up with a number of affected records will appear.
![Screenshot 2022-06-23 160638 (2)](https://user-images.githubusercontent.com/3777986/175379980-e18d13ad-2872-4f19-95ae-8aa2feda03c8.png)


We can go back to the main overview page (do not forget to unset any filters) and make sure that the conflict rate is reduced. 
![Screenshot 2022-06-23 160836](https://user-images.githubusercontent.com/3777986/175380583-1401a414-afee-4e29-952e-3d4cf586b2f3.png)


Well done! This is an example of propotypical implementation of the conflict resolution in C3PO. If you experience any issues, or have questions, please contact us. 




 