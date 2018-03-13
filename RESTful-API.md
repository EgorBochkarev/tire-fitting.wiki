# User:

## get all users

GET /user

## create user

POST /user

## view_profile(view car_info, user_name)

GET /user/{user_id}

## edit_profile(edit car_info, user_name)

PATCH /user/{user_id}

## delete_profile(?! if we decide to delete profiles in our application)

DELETE /user/{user_id}


# Order:

## get orders:

GET /order

## create_order:

POST /order

## edit_order:

PATCH /order/{order_id}

## get order history:

GET /order/{order_id}




# Service:

## get all servises

GET /service

## create_profile

POST /service

## view_profile(view serving_staff, service_name, location)

GET /service/{service_id}

## edit_profile(edit serving_staff, service_name, location)

PATCH /service/{service_id}

## delete_profile(?! if we decide to delete profiles in our application)

DELETE /service/{service_id}



# Status:

## get_all

GET /status

## create_status

POST /status



