# Meal Scheduler

Plan when to start cooking or reheating each dish so the meal is ready at your chosen serving time.

## Open the app

1. Unzip the download into a folder.
2. Double-click `index.html` to open Meal Scheduler in your browser. Keep `icon.png` in the same folder.

## Make a meal plan

1. Set the **Serving time** at the top of the page.
2. In **Dishes**, enter the first dish's name and the number of minutes it takes to cook or reheat. Use **Notes** for details such as temperature or preheating.
3. Choose the appliance in the dish's **Equipment** menu if you want the app to account for it. Click **Show equipment list** if you need to add an oven, grill, or another appliance. Dishes using the same equipment are scheduled one at a time. Choose **Unassigned** for dishes that can cook alongside the others.
4. Click **Add dish** for each additional dish.
5. Follow the **Schedule** from top to bottom. It shows when each dish should start and finish. **Print schedule** opens your browser's print dialog.

## Save a meal or start another

- **Save plan.** Under **Meal plans**, enter a name such as “Sunday dinner” and click **Save plan**. This saves the serving time, dishes, cooking times, equipment, and notes.
- **Open plan.** Choose a name under **Saved plans** and click **Open plan**. To save changes, click **Save plan** again using the same name, then confirm the replacement.
- **New plan.** Save the current meal first if you want to keep it. Click **New plan** to clear the dishes and reset the serving time to 6:00 PM. Your equipment list is ready to reuse.

## Move saved plans between a phone and a computer

1. On the device with your plans, click **Save plan** first if you want to include the meal you're working on.
2. Under **Meal plans**, click **Export saved plans**. The browser downloads a file with all your saved plans and the export time in its name, such as `Meal_Scheduler_Plans_2026-12-10T03-15-30Z.json`. The `Z` means the time is in UTC. On a phone, look for the file in Downloads or the Files app.
3. Send the file to your other device using email, AirDrop, or a shared folder.
4. Open Meal Scheduler on the other device, click **Import saved plans**, and choose the downloaded file. Find the imported meals under **Saved plans**.

Import keeps the plans already on that device. If two different plans have the same name, the incoming copy gets a number, such as “Sunday dinner (2)”. Importing the same file again skips copies that are already there.

Changes stay on the device where you make them. Export and import again whenever you want to transfer updates. You can also keep the exported file as a backup if you clear the browser's data.

## Publish on GitHub Pages

Place `index.html` and `icon.png` together in your GitHub Pages publishing folder. Keep those filenames so the page and icon load from the published address. The app runs without an account or server setup.
