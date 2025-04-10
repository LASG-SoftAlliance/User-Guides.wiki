## How To Generate a Bill

Before bill creation, ensure you have all the required details: Customer information (PayerID or fullname/corporate name), items. See this page to create a customer.

When all is ready, proceed to create a bill. See the image below:

![image](https://github.com/user-attachments/assets/13b3effd-ef73-429c-a842-fed76b45ba18)


 > Note the page above is defaulted to individual customer search. Use ****Switch to Corporate Search**** for non-individual.

1. Navigate to ****Manage Bill**** >> ****Create Bill****. 
2. Select the search parameter (PayerID, NIN/RC, or name).
3. Input the parameter into the search box.
4. Click on Search. This should return the customer record.
5. Open the customer details page using the __"view"__ icon.


The customer details page shown below displays a customer's transaction history. From this page you can also view outstanding bills and payments made.



![image](https://github.com/user-attachments/assets/32ce74e8-3c68-450c-aa0f-c9a148c9e958)


The customer details page above displays a customer's transaction history. From this page you can also view outstanding bills and payments made.


![image](https://github.com/user-attachments/assets/a9692778-6ac0-484a-9b99-1b7db6411ac2)

1. In the screen above, choose the items and set the quantity. You can add additional items using Add Items.
2. Click to preview.
3. Generate the bill after the preview.
4. Click the ****Create Bill**** button.

To integrate any of our services, you must create your corporate profile by visiting [Remita](https://login.remita.net/remita/registration/signup.spa). Creating your profile gives you access to your test credentials for integration into the staging environment. You will have access to your live credentials after integrating into the sandbox and carrying out a successful User Acceptance Test, which a Support Engineer will supervise.

### Retrieving your credentials
To retrieve your test credentials, please follow the steps below:

1. Login to your Remita profile.
2. On your dashboard overview page, click ***‘Setup Collections.’***
3. Select ***Yes*** on the pop-up question _'Will you be implementing an integration with Remita for your collections?’_ and click on ***‘Proceed.’***
4. Your profile status will be in TEST MODE, and you can see your test ***Public Key*** and ***Secret Key*** under the Credentials field.

If the service you integrate uses API Keys, you can work with test credentials in the detailed API Documentation.

After a successful User Acceptance Test, you must request to go live by following the steps below.

1. Login to your [Remita profile](https://remita.net/)
2. On the overview page on your dashboard, click on ***‘Setup Collections.’***

