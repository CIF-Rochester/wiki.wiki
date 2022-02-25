DNS records are managed through the IPA portal on [[Citadel]] (https://citadel.cif.rochester.edu)

# Adding a DNS Record

Go to https://citadel.cif.rochester.edu and login to your lab account. Then, navigate to Network Services > DNS > DNS Zones. Click on `cif.rochester.edu`. Press the `Add` button, located on the right side of the screen. Fill out the `Record Name` field, `Record Type`, and any additional fields needed for the specific record type (for example, `IP Address` for an A record). Then press `Add`.

Note: The DNS record will not be publicly accessible immediately, in the past it has taken about 30 minutes for the DNS record to be visible on the public DNS servers ([[dantooine]] and [[taris]]).

For giving a hostname to a new server, perhaps `example.cif.rochester.edu` for `***.***.220.49`, follow the above steps to create a record named `example` with type `A` and IP address `###.###.220.49`.

## Record Types

- `A`: Point to an IP address
- `CNAME`: Point to another CIF domain (ex. to point to `example.cif.rochester.edu`, just enter `example` for the host name field)