# 🏡WanderLust: Full-Stack Property Listing Web Application
WanderLust is an Airbnb-style property listing platform where users can browse, create, update and delete property listings. It is built with Node.js, Express.js, MongoDB (Mongoose) and EJS, following the MVC pattern and RESTful routing.

✨Features
Full CRUD for property listings (create, view, update, delete)
RESTful routing with all seven standard routes (index, show, new, create, edit, update, destroy)
MongoDB schema design with Mongoose, using embedded (nested) documents for images
Default value handling with custom setters so listing data stays consistent even when a field is left empty
Server-side rendered pages with EJS and a responsive UI using Bootstrap

🛠️ Tech Stack
Layer	        Technology
Backend	    Node.js, Express.js
Database	  MongoDB, Mongoose
Frontend	  EJS, HTML, CSS, Bootstrap
Tools	      Git, GitHub

🧭 RESTful Routes
Action	Method	Route	                      Purpose
Index	  GET	    /listings	              Show all listings
New	    GET	    /listings/new	          Form to create a listing
Create	POST	  /listings	              Add a new listing
Show	  GET	    /listings/:id	          Show one listing's details
Edit	  GET	    /listings/:id/edit	    Form to edit a listing
Update	PUT	    /listings/:id	          Update a listing
Destroy	DELETE	/listings/:id	          Delete a listing

📁 Project Structure
WanderLust/
├── models/        # Mongoose schemas (Model)
├── views/         # EJS templates (View)
├── routes/        # Express routes (Controller layer)
├── public/        # CSS, JS, static files
├── app.js         # Entry point
└── package.json

🗃️ Database Schema (Example)
js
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


🔮 Future Improvements
  . User authentication and authorization
  . Reviews and ratings for listings
  . Image upload to cloud storage
  . Search and filter by location and price
  . Map integration
