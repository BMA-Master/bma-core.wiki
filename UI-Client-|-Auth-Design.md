# The BMA application auth design is defined here.

Here we've defined the REST API end-points and the UI states that facilitate secure access to our apps.

While we illustrate email as being the verification vehicle, it could also be SMS, as the Correspondence silo supports both, as well as bi-directional communication.

We've defined a server-side signout feature in case we want to close the SSE connection. It will eventually time-out, but closing it intentionally is more efficient.

The password credentials are never transmitted over the network and are stored as hash values at rest.


<img alt="m5t_saas_auth_flow" src="https://github.com/user-attachments/assets/584d129d-100f-4267-9398-68ff154418a0" />


<img alt="Screenshot 2025-10-25 at 9 52 52 AM" src="https://github.com/user-attachments/assets/e39ca11f-7c7e-4430-9dd3-974c72cc9672" />



