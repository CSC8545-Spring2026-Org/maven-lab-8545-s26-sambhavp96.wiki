# Quickstart

After adding a .yaml file in the .github/workflows, updating its content to given boilerplate, and then pushing the changes triggers the push event and runs your workflow.

 
<img height="300" alt="Screenshot 2026-04-10 002456" src="https://github.com/user-attachments/assets/50c3a8a9-7cc7-4534-a19d-22bb0c8a4a18" />

The log shows each of the steps that was processed.

## Updating YAML file:

<img width="605" height="513" alt="image" src="https://github.com/user-attachments/assets/b684a477-ce38-4401-9dad-b7ecd612064c" />

After updating the yaml file, we push the change.

<img height="458" alt="image" src="https://github.com/user-attachments/assets/2898e216-2554-491c-9362-bcdc450f5b07" />

To verify that our push trigger is working correctly, we make a minor change, push the change.

<img height="229" alt="image" src="https://github.com/user-attachments/assets/8822ef8b-b777-4680-a555-44fbced2872f" />


<img height="467" alt="image" src="https://github.com/user-attachments/assets/f036c611-fc99-4517-9746-558dd552a4d6" />

# Scheduled Build

We update the YAML file to create a cron trigger to run a scheduled build. The should run every 12 minutes.

<img width="684" alt="Screenshot 2026-04-10 105111" src="https://github.com/user-attachments/assets/b5e9ba87-039a-4a30-938e-ee5e322ef19c" />

After pushing the changes, we can see our scheduled builds running:

<img height="456" alt="Screenshot 2026-04-10 105427" src="https://github.com/user-attachments/assets/877d2c17-f0a7-4d98-aa0b-4ca65b09f37c" />


# Adding Status Badge

Finally, we add a status badge to our README.md file, to show the status of our workflow.

<img width="1918" height="906" alt="image" src="https://github.com/user-attachments/assets/9ea7968e-36dd-4812-8087-4f5346d8d6ed" />

