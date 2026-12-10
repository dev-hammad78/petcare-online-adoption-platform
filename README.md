# PetCare for Java

Extract the whole archive. Install a JDK (Java Development Kit) version 21 or newer. From the extracted PetCare-Java folder run:

    java -cp lib/h2.jar PetCare.java

Open http://localhost:8000 in your browser. Press Ctrl+C in the terminal to stop. To use another port, add the port number at the end of the command.

PetCare.java contains all application logic and generates the browser pages and their styling on the server. The embedded H2 database driver and six illustrative pet photographs are included. The application works offline and binds to the local computer.

On first launch, PetCare creates data/petcare.mv.db. Keep the data folder between runs. This edition starts with a fresh database. Existing Python/SQLite data is not imported.

## Try an adoption

Browse the six starter profiles. Create a Shelter account and publish a listing through My account. Sign out, create an Adopter account, save that listing as a favourite, and apply. Sign back in as the shelter to review the application. Approval closes the listing and declines other pending applications for the same pet. Sample profiles have no shelter owner. New listings use a bundled illustrative photo for their species.

## Project assets

Database: H2 2.3.232, distributed by the H2 project under MPL 2.0 or EPL 1.0. Project: https://h2database.com/ . Source: https://github.com/h2database/h2database/tree/version-2.3.232 .

Illustrative photography from Unsplash (https://unsplash.com/license). Source image references:

- Bruno: https://images.unsplash.com/photo-1543466835-00a7907e9de1
- Luna: https://images.unsplash.com/photo-1514888286974-6c03e2ca1dba
- Clover: https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308
- Milo: https://images.unsplash.com/photo-1552053831-71594a27632d
- Pip: https://images.unsplash.com/photo-1552728089-57bdde30beb3
- Olive: https://images.unsplash.com/photo-1573865526739-10659fec78a5
