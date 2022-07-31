### Snack: Learning Software For Nutrition

***

### Activity #1
Create three mixes that provide 40 grams of dietary fiber. 

### Activity #2
Add three of your favorite foods to Snack's Food List.

### Activity #3
Create three mixes that provide 2000 Kcals.

### Activity #4
Calculate what your sodium and saturated fat intake is.

### Activity #5
Create three mixes that provide 40 grams of dietary fiber and 50 grams of protein.

### Activity #6 (Advanced, for developers and for debugging purposes): 
Double check generated linear programming models using [lpsolve](https://sourceforge.net/projects/lpsolve/)
"Nutrient (g)" constraint is used to specify how much of a nutrient (in grams) should be in the mix. A mix represents a meal or your food for the whole day.

How much food do I need to eat to get the recommended 40 grams of fiber?

***

"Nutrient (%)" constraint is used to specify what percentage of the nutrient total should come from a specific food item. It is used in conjunction with another constraint.

I need to eat 40 grams of fiber and my fiber sources will be beans and veggies. Beans should contribute 40% of total fiber in mix.

***

"Food (g)" constraint is used to specify how much of a nutrient (in grams) a specific food should contribute to the mix.

I would like to eat 100 grams of a complete protein and I choose to eat chicken. 

***

"Food Ratio" constraint is used to specify how much of a nutrient contributed by a food item should be compared to a nutrient in another food item. It is used in conjunction with another constraint.

A caveat, software may not use specified constraint. Software always picks lowest calorie combination. Specifying this type of constraint may make combination more expensive therefore software will pick something else if less caloric (cheaper) option exists.

I would like veggies to contribute twice as much fiber than beans in my salad. Total fiber should be 40 grams.

***

"Nutrient Ratio" constraint is used to specify how much of a nutrient in the mix should be compared to another nutrient. It is used in conjunction with another constraint.

I would like to add a bit of essential fatty acids (alpha-linolenic acid and linoleic acid) to my salad. I would like them to be in a ratio of 1 to 1. I will be eating 4 grams of alpha-linolenic acid (for example).

***

When no solution exists which satisfies all the constraints specified, Snack will show "No Feasible Solution" message

In this example, we have asked Snack to calculate how much apple we would need to fulfill two requirements, first requirement is that mix have 40 grams of fiber and second that mix have less than 20 grams of fiber.

### Definitions

* Energy, Gross (kcal): protein(g) * 4 + fat (g) * 9 + carbsbydifference (g) * 4 + alcohol (g) * 6.93
* Energy, Digestible (kcal): protein(g) * 4 + fat (g) * 9 + digestiblecarbohydrate (g) * 4 + alcohol (g) * 6.93
* Energy, No Protein (kcal): fat (g) * 9 + digestiblecarbohydrate (g) * 4 + alcohol (g) * 6.93
* Energy, Protein (kcal): protein(g) * 4
* Energy, Fat (kcal): fat (g) * 9
* Energy, Alcohol (kcal): alcohol (g) * 6.93
* Digestible Carbohydrate (g): Total Carbohydrate (g) - Fiber (g)
* Total Carbohydrate (g): Carbohydrate By Difference (g)
