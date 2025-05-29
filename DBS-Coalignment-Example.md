# Welcome to the SlicerDBSCoalignment Wiki!

This guide will show you how to test the module for the **DBS-Coalignment** plugin in 3D Slicer.

---

## Step 1: Search for the `SampleData` Module

First, open the module search bar in 3D Slicer and type `SampleData` to locate the **SampleData** module.

<img src="https://github.com/user-attachments/assets/ca6772cc-7e69-4c85-812c-fb99b88048c3" width="500"/>

---

## Step 2: Load an Example Dataset

In the **DBSShiftPrediction** module, load the example dataset called **"OR Scene"**. This dataset will be used for testing the DBS-Coalignment functionality.

<img src="https://github.com/user-attachments/assets/2d69dd87-a2f7-4a83-a35b-8f0ab3c03ad1" width="400"/>

---

## Step 3: Open the DBSCoalignment Plugin

Open the **DBSCoalignment** plugin to begin the alignment process.

<img src="https://github.com/user-attachments/assets/1471808c-d6be-40f2-9ae1-d6312b1c5913" width="400"/>

---

## Step 4: Select the Feature Text File

Choose the **Feature Text File** to provide the input data for the algorithm.

<img src="https://github.com/user-attachments/assets/20b7361f-ebfa-43c2-ac7c-290281184cbe" width="300"/>

---

## Step 5: Select the STN Model

Load the **STN model** as the anatomical structure of interest.

<img src="https://github.com/user-attachments/assets/8e3e99a3-a7c4-4eca-ac40-715e79c39658" width="400"/>

---

## Step 6: (Optional) Edit Hyperparameters

If needed, adjust the **hyperparameters** to fine-tune the alignment.

<img src="https://github.com/user-attachments/assets/8c56ea28-db21-451f-92af-1b012deaab11" width="400"/>

---

## Step 7: Click the Estimate Button

Finally, click on the **Estimate** button to apply the alignment algorithm.

<img src="https://github.com/user-attachments/assets/2679ca6a-fd5f-4a60-8b79-29fb71a9de9c" width="400"/>

---

## Final Results

At the end, you will see the **shifted electrodes** according to the data received from the exploratory electrodes during the surgery. You can inspect the updated model positions and observe how the transformation works. The visualisation tools in Slicer will help you confirm the accuracy and effectiveness of the alignment.

