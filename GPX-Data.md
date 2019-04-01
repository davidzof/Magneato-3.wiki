# Handling GPX Data

Magneato can automatically analyse GPX GPS (Global Positioning System) Exchange Format files of the type produced by GPS or smartphones.  This information is returned to a Magneato edit template as prefilled data. The following data is extracted:

1. Name
1. Distance (kilometers)
1. Climb (meters)
1. Descent
1. Minimum Elevation
1. Maximum Elevation
1. Start Latitude
1. Start Longitude
1. Uploaded GPX file information (Alpaca JSON format)
1. Magneato MetaData
1. Date MM/DD/YYYY format

These are inserted into a JSON string as numbered parameters.

> "{\"title\":\"%1$s\",\"trip_date\":\"%$10s\",\"distance\":%2$.3f,\"climb\"$3:%d,\"descent\":$4%d,\"min\":%$5d,\"max\":%$6d,\"location\":{\"lat\":%$7s,\"lon\":%$8s},%s,\"metadata\":%$9s}";
       