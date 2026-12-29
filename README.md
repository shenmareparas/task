<h1 align="center">Product Catalog</h1>

A Flutter product browser that loads images, descriptions and prices from the Platzi Fake Store API using HTTP and Provider.

## Run locally

Use Flutter with Dart 3.5.4 or later in the 3.x series and Chrome. The catalog needs an internet connection.

```sh
git clone https://github.com/shenmareparas/task.git
cd task
flutter pub get
flutter run -d chrome
```

## Follow a product from API to screen

1. [ApiService](lib/data/services/api_service.dart) requests `https://api.escuelajs.co/api/v1/products` and converts the response into [product models](lib/data/models/product_model.dart).
2. [ProductRepository](lib/domain/repositories/product_repository.dart) supplies the list to the [controller](lib/presentation/controllers/product_controller.dart), which tracks loading, results and request errors.
3. The [list screen](lib/presentation/ui/screens/product_list_screen.dart) renders a [card](lib/presentation/ui/widgets/product_card.dart) for each item.

If a card shows a broken-image icon, check the image URL for that product. If the entire list fails to load, check the API response first. The public catalog can change between runs.
