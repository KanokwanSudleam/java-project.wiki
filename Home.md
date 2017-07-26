10 อันดับเมืองที่มีพื้นที่มากที่สุด 

SELECT city.Name,country.Name,country.SurfaceArea FROM `city`,`country`
WHERE city.CountryCode = country.Code
ORDER BY country.SurfaceArea DESC
LIMIT 10
