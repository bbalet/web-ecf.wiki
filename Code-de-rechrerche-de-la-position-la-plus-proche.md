Position inférieure à 10 km (suffisant quand les cinéma sont dans des villes différentes)

https://stackoverflow.com/questions/31636676/how-to-find-nearest-location-by-latitude-and-longitude

SELECT * , (3956 * 2 * ASIN(SQRT( POWER(SIN(( $lat - LatOnTable) *  pi()/180 / 2), 2) +COS( $lat * pi()/180) * COS(LatOnTable * pi()/180) * POWER(SIN(( $long - LongOnTable) * pi()/180 / 2), 2) ))) as distance  
from yourTable  
having  distance <= 10 
order by distance