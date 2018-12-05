### Almis Web Engine - **[Home](home)**
---

# **AWE 3.2 Migration guide**

##  **XML files**

###  **Screens**

- Complex validations have changed. See [new validation rules](https://git.almis.com/awe-team/awe/wikis/validation-3.2.)

Ex: `validation="required {maxlength:4}"` should be changed to `validation="{required:true,maxlength:4}"`

(generate full object with validation data, instead of separated ones).

- AWE 3.2 has a new grid which doesn't allow HTML code. To render HTML code use instead the  `formattedText` [new component](https://git.almis.com/awe-team/awe/wikis/grids#formatted-text-column-component).

## **Java files**

**DataList.java**

- Sort method in DataList has changed from:
````java
public void sort(List<String> sortList, List<String> orderList)
``` 
to 
```java
public void sort(List<SortColumn> sortList)
```

- Distinct method in DataList has changed from:
````java
public void distinct(List<String> fields)
``` 
to 
```java
public void distinct(List<SortColumn> sortColumns)
```

## **Selenium tests**

- To select column and row in grids, check the `column-id` and `row-id` attributes instead of `column` and `row` attributes

- To select a row in a grid, you must specify a `column-id` and a `row-id`.

