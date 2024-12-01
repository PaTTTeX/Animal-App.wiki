# Edit Animal Component
The Edit Animal component lets users edit an animal's details. When the user selects an animal to edit, the form is pre-filled with the animal's current information. After making changes, the user can submit the form to update the data.

## Key Features:
Fetch Animal Data: When the component loads, it fetches the animal's data based on the id from the URL.
Edit Animal Info: Users can update the animal's name, species, habitat, and image URL.
Submit Changes: Upon form submission, the updated data is sent to the backend and saved.
Redirect: After a successful update, the user is redirected to the animal list page.

## How It Works:
Fetch Existing Data: The useEffect hook gets the animal data from the API when the component loads.
State Management: The useState hook stores the values of the animal’s details.
Form Handling: The form updates the state as the user types, and on submission, a PUT request updates the data.
Error Handling: If an error occurs, it's logged in the console.

### Click the Edit Button:
To start editing an animal’s details, click on the Edit button.

![image](https://github.com/user-attachments/assets/f76255d4-f904-40a0-a632-cae758887a1c)

### Update Information:
You can now update the animal’s name, species, habitat, and image URL.

![image](https://github.com/user-attachments/assets/30db916b-cd4e-4142-a57f-8a0af22d3f0d)

### Save Changes:
After editing, the updated information is displayed. The changes will be saved and reflected in the list.

![image](https://github.com/user-attachments/assets/ea2187ba-18ce-48ac-9cf6-6fffe7378f32)

