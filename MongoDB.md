Nous utiliserons une instance free tier sur MongoDB Atlas

Pour le regroupement par titre de film sur les 7 derniers jours:

/* global use, db */

// Select the database to use.
use('Cinephoria');

db.Booking.aggregate([
    {
      $match: {
        timestamp: {
          $gte: new Date(new Date().setDate(new Date().getDate() - 7))
        }
      }
    },
    {
      $group: {
        _id: "$movieTitle",
        tickets: { $sum: "$tickets" }
      }
    },
    {
      $sort: {
        tickets: -1
      }
    }
  ])


Pour l'insertion

/* global use, db */

// Select the database to use.
use('Cinephoria');

// Insert a few documents into the sales collection.
db.getCollection('Booking').insertMany([
  { 'movieTitle': 'The Godfather', 'tickets': 1, 'timestamp': new Date() },
  { 'movieTitle': 'The Godfather', 'tickets': 4, 'timestamp': new Date() },
  { 'movieTitle': 'The Godfather', 'tickets': 6, 'timestamp': new Date() },
  { 'movieTitle': 'The Dark Knight', 'tickets': 1, 'timestamp': new Date() },
  { 'movieTitle': 'Schindler\'s List', 'tickets': 12, 'timestamp': new Date() },
  { 'movieTitle': 'Pulp Fiction', 'tickets': 1, 'timestamp': new Date() },
  { 'movieTitle': 'The Lord of the Rings: The Return of the King', 'tickets': 2, 'timestamp': new Date() },
  { 'movieTitle': 'Il buono, il brutto, il cattivo', 'tickets': 2, 'timestamp': new Date() },
  { 'movieTitle': 'The Dark Knight', 'tickets': 2, 'timestamp': new Date() },
  { 'movieTitle': 'The Dark Knight', 'tickets': 1, 'timestamp': new Date() },
]);


Pour tout lister

/* global use, db */


// Select the database to use.
use('Cinephoria');

db.getCollection('Booking').find();



