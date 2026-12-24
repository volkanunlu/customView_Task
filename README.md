# Shoptech

An e-commerce app for Android, written in Java. This was my graduation project, and it helped me get my job at Softtech.

*Android için Java ile yazılmış bir e-ticaret uygulaması. Bitirme projemdi ve Softtech'e girmemi sağladı.*

<p align="center">
  <img src="https://user-images.githubusercontent.com/36553214/198863162-0c81a79e-09dd-4c04-aadd-35f044cb7e41.png" width="23%" alt="Home screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863156-c109bf6f-e941-471a-bab5-2e7e4e7d013f.png" width="23%" alt="Product detail screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863157-1a026b80-a355-4876-82e6-a508ff5436ee.png" width="23%" alt="Add address screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863170-ce289b5c-0d0a-4758-9718-0ba1e637ce39.png" width="23%" alt="Payment screen" />
</p>

## What it does

- Sign up and sign in
- Browse products by category
- Save favorite products
- Add and manage delivery addresses
- Place an order

## The interesting part

The address form is not a fixed layout. The app downloads a JSON description of the form and creates the views from it at runtime.

## Tech stack

- **UI:** Java, XML layouts, View Binding, Glide, ImageSlideshow
- **Backend:** Firebase Authentication, Firestore, Storage
- **Data:** Retrofit, RxJava, Room, SharedPreferences

## Run it

Open the `ECommerceApp` folder in Android Studio and run the `app` configuration.

<details>
<summary>More screens</summary>
<p>
  <img src="https://user-images.githubusercontent.com/36553214/198863167-9a99559a-7246-4084-be3e-0fb412086aad.png" width="23%" alt="Sign in screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863166-ba9ada26-734e-411a-a840-3014e878cd4d.png" width="23%" alt="Category screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863164-d626aa5d-47c0-44c3-b34f-84fcbc104cc5.png" width="23%" alt="Favorites screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863159-e5a1b644-6820-4521-b4d6-91d334e78ab8.png" width="23%" alt="Addresses screen" />
  <img src="https://user-images.githubusercontent.com/36553214/198863165-096c474b-9423-4a41-9b55-e9ebecc268e1.png" width="23%" alt="Order completed screen" />
</p>
</details>
