### Snack xml export file (schema v5)
To make older xml export files compatible with Snack 1010 just add the ```<meal_list/>``` and ```<meal_food_allocation_list/>``` elements. Here is an example of the data exchange file.
* [Schema v5](https://xjrga.github.io/schemas/snack.xsd)
* [Chicken, rice and veggies](https://xjrga.github.io/snack/examples/chicken_rice_and_veggies.xml)
* [Chicken, rice and veggies (without meal plan)](https://xjrga.github.io/snack/examples/chicken_rice_and_veggies_no_meal_plan.xml)
* [Empty xml doc](https://xjrga.github.io/snack/examples/snack_data_exchange_doc.xml)
***
You can now import your food items into your own food categories by simply modifying the data exchange document. The way the import works is that it will create whatever data does not exist. If a food item or category exists it just will skip that. A food item may belong to one or more food categories.
***
### Snack xml export file (schema v4)
To make older xml export files compatible with Snack 870 just add **nutrientid** element to **mix** element and **energy_fat_and_carbohydrate** element to **food** elements.
***
### Snack xml export file (schema v3)
To make older xml export files compatible with Snack 861 just add **nutrientid** element to **mix** element.

![Snack Screenshot](https://xjrga.github.io/snack/images/snack860/schema_v2_v3_diff.png)

***


