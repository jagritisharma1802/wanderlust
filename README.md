# 🏡 WanderLust: Full-Stack Property Listing Web Application

WanderLust is an Airbnb-style property listing platform where users can browse, create, update and delete property listings. It is built with **Node.js, Express.js, MongoDB (Mongoose) and EJS**, following the **MVC pattern** and **RESTful routing**.

> 🔗 Live demo: `[add link if deployed]`

---

## ✨ Features

- Full **CRUD** for property listings (create, view, update, delete)
- **RESTful routing** with all seven standard routes (index, show, new, create, edit, update, destroy)
- **MongoDB schema design with Mongoose**, using embedded (nested) documents for images
- **Default value handling with custom setters** so listing data stays consistent even when a field is left empty
- Server-side rendered pages with **EJS** and a responsive UI using **Bootstrap**

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Frontend | EJS, HTML, CSS, Bootstrap |
| Tools | Git, GitHub |

## 🧭 RESTful Routes

| Action | Method | Route | Purpose |
|---|---|---|---|
| Index | GET | `/listings` | Show all listings |
| New | GET | `/listings/new` | Form to create a listing |
| Create | POST | `/listings` | Add a new listing |
| Show | GET | `/listings/:id` | Show one listing's details |
| Edit | GET | `/listings/:id/edit` | Form to edit a listing |
| Update | PUT | `/listings/:id` | Update a listing |
| Destroy | DELETE | `/listings/:id` | Delete a listing |

> `PUT` and `DELETE` are enabled from HTML forms using `method-override`. *(Remove this line if you did not use it.)*

## 🗃️ Database Schema (Example)

```js
const listingSchema = new Schema({
  title: { type: String, required: true },
  description: String,
  image: {
    filename: { type: String, default: "listingimage" },
    url: {
      type: String,
      default: "https://example.com/default-image.jpg",
      set: (v) => (v === "" ? "https://example.com/default-image.jpg" : v),
    },
  },
  price: Number,
  location: String,
  country: String,
});
```

The `image` field is an **embedded document** with `filename` and `url`. The custom `set` function replaces an empty URL with a default image.

> ✏️ *Replace this snippet with your actual schema.*

## 📁 Project Structure

```
WanderLust/
├── models/        # Mongoose schemas (Model)
├── views/         # EJS templates (View)
├── routes/        # Express routes (Controller layer)
├── public/        # CSS, JS, static files
├── app.js         # Entry point
└── package.json
```

> ✏️ *Adjust to match your real folder structure.*

## 🚀 Getting Started

**Prerequisites:** Node.js (v18+) and MongoDB (local or Atlas)

```bash
# 1. Clone the repository
git clone https://github.com/<your-username>/<repo-name>.git
cd <repo-name>

# 2. Install dependencies
npm install

# 3. Make sure MongoDB is running, then start the app
node app.js
```

Open **http://localhost:8080/listings** in your browser. *(Use your actual port.)*

If you use environment variables, create a `.env` file:

```
MONGO_URL=your_mongodb_connection_string
```

## 📸 Screenshots

| Index Page | Show Page |
|---|---|
| `![Index](screenshots/index.png)` | `![Show](screenshots/show.png)` |

## 🔮 Future Improvements

- User authentication and authorization
- Reviews and ratings for listings
- Image upload to cloud storage
- Search and filter by location and price
- Map integration

## 👩‍💻 Author

**Jagriti Sharma**
B.Tech Computer Science, Banasthali Vidyapith
📧 jagritisharma1802@gmail.com | [LinkedIn](#) | [GitHub](#)
