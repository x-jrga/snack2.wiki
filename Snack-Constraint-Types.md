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