## Run the application
Run the command `mvn install spring-boot:run` in the terminal of the IDE

## List a catalog of the products
In the terminal, run the command `curl -X GET localhost:8080/products`

## Display the details of a given product
To run the command, the `product_id` must be known. It can be found by running the above command to see the full catalog of products

In the terminal, run the command `curl -X GET localhost:8080/products/{product_id}`

## Add a product to a shopping cart
There are only two carts by default, so `cart_id` can be set to either 1 or 2

In the terminal, run the command `curl -X POST localhost:8080/carts/{cart_id}/add?productId={product_id}`

## Remove a product from a shopping cart
In the terminal, run the command `curl -X GET localhost:8080/carts/{cart_id}/remove?productId={product_id}`

## List the contents of a cart
In the terminal, run the command `curl -X GET localhost:8080/carts/{cart_id}`

## View the contents of the database
The contents of the database can be viewed by navigating to `localhost:8080/h2-console` with the JDBC URL as `jdbc:h2:mem:bell-challenge`, username `sa` and blank password