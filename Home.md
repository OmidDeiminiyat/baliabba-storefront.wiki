## Create a loading screen
   Dependencies: an Id for a specific part, and url
   a gif or css animation or text
   

## GetProductData
   Dependencies: fetch product from database
   fetch to get products
   send data to RecievedData


## GetCategoryData
   Dependencies: Category name
   fetch to get category
   send data to RecievedData


## RecievedData
   check if data has Error
   If error send error to ErrorSystem 
   else
   send data to CreateProductView

## Errorsystem
   Hvas er propblem
   Console.log
   Show Error

## CreateProductView
   Dependencies: id for a specefic section
   Kill the Loading screen
   create a ProductView


## CreateCategoryView
   Dependencies: id for a specific ul/li
   Create a CategoryView

