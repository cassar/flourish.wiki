Moving from the current architecture of members contributing to a shared pool with Australian dollars into an Australian Bank account with an Australian PayID identifier.

The new architecture will be based around P2P transfers which will be determined by pledges made to the shared pool every week.

This will allow members to receive dividends from any other members from around the world.

- The payid attribute on Member will be purged of data and replaced with a paypalid field.
  - Members will need to have a paypal supported currency assigned to their profile.

- Contributions will be re architect-ed to become Pledges.
  - The Pool will then become the sum of Pledges for a given week rendered in a members chosen currency.

- Payouts will be re architect-ed to become Transfers.
  - When Dividends are issued, Transfers will be created between members to facilitate the payment of full dividends.