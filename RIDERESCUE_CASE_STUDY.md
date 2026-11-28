# RideRescue Engineering Case Study

RideRescue is a live mobile auto repair platform serving southeastern Wisconsin. I founded RideRescue and built the customer website and service manager after 20 years in automotive repair.

[Visit the live site](https://www.getriderescue.com/) · [Back to my portfolio](./README.md)

![RideRescue homepage with the vehicle selector and Schedule a repair link](./assets/riderescue-homepage.png)

## From vehicle selection to service

Customers select their vehicle by make, year, model, trim, and engine, then see applicable services and available prices. Once they request service, staff use the service manager to review the request, assign a technician, coordinate an arrival window, and share progress. Staff can also publish a digital inspection with condition ratings, measurements, and notes to the customer's dashboard.

## Engineering decisions

- **Keep the exact vehicle selection through pricing.** The Flask and JavaScript picker queries a server-side SQLite catalog. The displayed vehicle label can be shortened for readability while the underlying catalog selection stays intact. Trim-only records show “Engine not specified” and still load their applicable services.
- **Share service records across customer and staff views.** Staff update the request in the service manager, and customers see the resulting progress in tracking. Inspection results are attached to the relevant request so customers can review the findings in context.
- **Deploy the application and catalog with separate access rules.** Linux on AWS Lightsail runs Flask behind Nginx and HTTPS. The app reads the catalog server-side and exposes rate-limited lookups that return the choices needed for booking.

## How I verified it

I tested exact vehicle lookup and fallback labels, then checked the public selection flow on desktop and mobile. I also checked that a trim with incomplete engine details still returned its service categories. Workshop regression tests cover service requests, staff actions, and inspection publishing.

## Try the vehicle workflow

Open the site and select **Tap to select your ride**. Pick a vehicle and browse the services that match it. [Open RideRescue](https://www.getriderescue.com/)

**Stack** · Python · Flask · JavaScript · SQLite · Linux · Nginx · AWS Lightsail
