# The BMA application auth design is defined here.

Here we've defined the REST API end-points and the UI states that facilitate secure access to our apps.

While we illustrate email as being the verification vehicle, it could also be SMS, as the Correspondence silo supports both, as well as bi-directional communication.

We've defined a server-side logout feature in case we want to close the SSE connection. It will eventually time-out, but closing it intentionally is more efficient.

The password credentials are never transmitted over the network and are stored as hash values at rest.

<img width="1279" height="1536" alt="m5t_saas_auth_flow" src="https://github.com/user-attachments/assets/d885bd4f-d2f1-4e47-8aa1-7d2fc3359665" />
