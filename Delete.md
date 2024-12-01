# Delete Animal Component

The Delete Animal component allows users to remove an animal from the AnimalList app. By selecting an animal from the list, the user can delete its details from the database. After deletion, the list of animals is updated accordingly.

## Key Features:

Delete Animal: Users can delete an animal from the system by selecting the delete option.
Confirmation: A confirmation action ensures that the user intentionally wants to remove the animal.
Update Animal List: Once the animal is deleted, the animal list is refreshed, removing the deleted entry from the UI.

## How It Works:
Delete Action: The delete functionality is triggered when the user clicks on the delete button for a specific animal.

![image](https://github.com/user-attachments/assets/2dca4ede-025c-49b8-b560-60371587518f)

API Call: The DELETE request is made to the backend using Axios to remove the animal from the database.
List Refresh: After the animal is successfully deleted, the list of animals is refreshed to reflect the change.

![image](https://github.com/user-attachments/assets/164619a3-bb5e-4a5f-9721-9c7cc34d1d05)
