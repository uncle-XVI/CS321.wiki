The Sequence Diagrams of the Project.

Xiayoue's diagrams (Approved by Akshita):
**Switch to Workout Plan View**
The User clicks the navigation link, triggering the ViewController to switch the active view and hide other interfaces. The ViewController then requests
plan table for display.
<img width="1574" height="1505" alt="Sequence Diagrams 1" src="https://github.com/user-attachments/assets/0c3be90b-46b7-4702-8c17-940e7a216186" />

**Add a New Workout Plan**
The User fills out the form and submits it; FormHandler validates and collects input data before calling WorkoutPlanManager to create and store a new WorkoutPlan instance. After a successful addition, the form is cleared, and ViewController refreshes the current view to show the updated plan list.
<img width="1588" height="1534" alt="Sequence Diagrams 2" src="https://github.com/user-attachments/assets/e578b0db-7c25-42f1-9787-1e9db02c73c5" />

**Delete a Workout Plan**
The User clicks the Delete button, and ViewController retrieves the target plan ID and calls the deletion method in WorkoutPlanManager. The manager removes the plan by filtering the array, after which ViewController fetches the updated dataset and re-renders the view to reflect the change.
<img width="1566" height="1523" alt="Sequence Diagrams 3" src="https://github.com/user-attachments/assets/0a9b02e9-e599-4cfb-b124-f0e9f28e0066" />

Akshita's diagrams:(Approved by Xiaoyue)
<img width="8000" height="900" alt="28653" src="https://github.com/user-attachments/assets/8efc3960-4cb3-46a8-9562-4d6eadb82f3d" />

<img width="8000" height="900" alt="79244" src="https://github.com/user-attachments/assets/1baf572b-3133-410e-a17c-7fa20a5f9011" />
