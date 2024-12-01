# Add Animal Component

The Add Animal component allows users to add new animals to the AnimalList app. The form captures key information such as the animal's name, species, age, habitat, and image URL. Upon submission, the data is sent to the backend and the user is redirected to the animal list page.

## Key Features:

Form Fields: Users can input the animal's name, species, age, habitat, and image URL.
Submit Data: Once the form is filled out, the user can submit the form to add the new animal to the system.
Redirect: After a successful submission, the user is redirected to the "View" page where they can see the updated list of animals.

## How It Works:

![image](https://github.com/user-attachments/assets/4ed1b5da-9d73-47dc-8d57-5e96329dfa6d)

State Management: Each input field in the form is connected to a state variable using the useState hook, ensuring that the data entered by the user is stored locally.

![image](https://github.com/user-attachments/assets/fa403381-71c1-451b-8522-9ba19f404d32)

Form Submission: On form submission, the handleSubmit function is called. It sends the animal data to the backend via a POST request using Axios.
Redirect on Success: Once the animal is successfully added, the user is redirected to the /view route using the navigate hook.

![image](https://github.com/user-attachments/assets/471435c9-ce69-46ae-aaf9-b5a1ced26764)




