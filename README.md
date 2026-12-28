# Catalog App

A small shopping app built with Flutter. You browse products from a REST API, search them, open their details and add them to a basket.

This is a practice project. I used it to go through the main steps of an online store in Flutter, from loading the products to a simulated checkout.

**Flutter · Dart · REST API**

## The idea

Many small sellers show their products through social media posts and take orders by message. It works, but customers have to scroll to find a product and ask for the price of each one.

What they are missing is often not a full e-commerce system, only a clean catalog: products, prices, a search box and a basket. This app is a simple version of that. Because the products come from an API, the same interface could show another seller's catalog by changing the data source.

## Features

- Product grid loaded from a remote API
- Search by name while typing
- Product page with image, price and description
- Basket with a running total
- Simulated checkout, with no real payment

## A technical detail: images from another server

Flutter draws web pages on a canvas, and to do that it needs direct access to the image data. Browsers block this when the images come from another server that doesn't explicitly allow it (CORS). The product data loads, but the pictures don't.

A normal HTML `<img>` element doesn't have this restriction, because it only displays the image and never hands the data to the page. So I placed real `<img>` elements inside the Flutter layout with `HtmlElementView`.

The trade-off is that this code uses browser-only libraries, so the app currently runs on the web and not on Android or iOS. The next step would be Flutter's own `Image.network`, which newer versions can fall back to an `<img>` element when needed. That would remove the custom code and open the app to mobile as well.

## Running it locally

You need a recent version of [Flutter](https://docs.flutter.dev/get-started/install) (Dart 3.11 or newer) and Chrome.

```bash
git clone https://github.com/ibahars/catalog-app.git
cd catalog-app
flutter pub get
flutter run -d chrome
```

## Author

**Bahar Işıklı** · [GitHub](https://github.com/ibahars)
