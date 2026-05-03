**Speaker Notes – Authentication Explanation**

In this system, we are using **API Key–based authentication**, which is mainly used for communication between systems instead of users.

So instead of a user logging in with username and password, our pipeline (which is an automated system) sends a **secret key** along with every API request. This key is called an API key.

The API receives the request and checks:

* “Does this request have a valid API key?”
* “Does this key match what I have stored securely (like in environment variables or Azure Key Vault)?”

If the key is valid, the request is allowed and the pipeline continues processing the email.
If the key is invalid or missing, the API rejects the request with an unauthorized error.

This type of authentication is commonly called:

* **API Key Authentication**
* or more specifically, **Service-to-Service (Machine-to-Machine) Authentication**

We use this approach because:

* There is no human user involved
* It is simple and fast
* It works well for internal automated pipelines

In production, we store the API key securely using tools like Azure Key Vault and never hardcode it in the code.

So in short:
**Only systems that know the secret API key are allowed to access the API.**
