# Business Need:
One of the critical functions that we provide for our clients is the ability to pay for their employees’ benefits packages. A portion of these costs are deducted from their paycheck, and we handle that deduction. Please demonstrate how you would code the following scenario:
* The cost of benefits is $1000/year for each employee
* Each dependent (children and possibly spouses) incurs a cost of $500/year
* Anyone whose name starts with ‘A’ gets a 10% discount, employee or dependent

We’d like to see this calculation used in a web application where employers input employees and their dependents, and get a preview of the costs. This is of course a contrived example. We want to know how you would implement the application structure and calculations and get a brief preview of how you work.
## Please implement a web application based on these assumptions:
* All employees are paid $2000 per paycheck before deductions
* There are 26 paychecks in a year


***
### **SOLUTION**
***
Considering the requirements of calculating the deductions and costs for an employee and their benefits with the given information and discounts that needs to be applied, the application need a way to enter this information. It isn't required to store this information, so the database layer as in storing and retrieving records part has not been implemented. 

Given requirements are coded in as constants. Other important aspect to notice is that costs and number of paychecks will lead to never ending decimals in the calculations but in the world of money and currencies we need to consider only 2 decimals, least being 1 penny. So, taking the rounding of the calculations and reevaluating the last paycheck so the total calculations will sum up to the totals perfectly with out losing any money. 


Home Page 

![HomePage](https://user-images.githubusercontent.com/100801082/156457992-ce818178-4ef1-46cd-8606-e48dc8c3cefc.png)

Employee Information Entry Page

![EmployeeEntryPage](https://user-images.githubusercontent.com/100801082/156457561-3ac27d00-b69b-416c-8072-6fae3ee4c093.png)

Employee Information With Dependents Entry Page
  
![EmployeeEntryWithDependentPage](https://user-images.githubusercontent.com/100801082/156457681-535e417b-0ef6-4050-9673-88d383c2b4a1.png)

Result Page 

![ResultsPage](https://user-images.githubusercontent.com/100801082/156458040-f11a065a-078a-47d9-a27a-3776e95f6f67.png)

### Technologies Used In This Project 
* Visual Studio Professional 2017 
* AutoMapper 9.0.0
* BeginCollectionItem 1.2.1
* Bootstrap 3.3.7
* jQuery 3.3.1
* Unity.MVC 5.11.1 

To run the project, please install the above mentioned packages and references respectively as required. 

