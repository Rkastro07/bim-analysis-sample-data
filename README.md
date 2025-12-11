# bim-analysis-sample-data
Sample files (.IFC and .PLY) to test the BIM Analysis App. Created for Gemini Vibe Coding Hackathon
# 🏗️ BIM Analysis App - Sample Data

This repository contains sample datasets designed to test the **BIM Analysis API**, submitted for the **Gemini Vibe Coding Hackathon**.

These files allow judges and users to experience the **Brute Force Alignment** and **Anti-Leaking** features without needing their own construction data.

## 📂 Files Included

* **`model.ifc`** (Industry Foundation Classes)
    * A sample BIM model representing the planned structure.
    * Contains walls, slabs, and structural elements with standard metadata.

* **`scan.ply`** (Polygon File Format)
    * A 3D Point Cloud scan representing the "as-built" reality.
    * *Note:* The coordinates in this file are intentionally offset to demonstrate the app's automatic alignment capabilities.

## 🚀 How to Test

1.  **Download** the `.ifc` and `.ply` files from this repository (click on the file > download icon).
2.  Open the **BIM Analysis App** (Link in the Kaggle Submission).
3.  Upload the **`model.ifc`** in the BIM Model slot.
4.  Upload the **`scan.ply`** in the Point Cloud slot.
5.  Wait for the processing to see:
    * **Automatic Alignment:** The app will fix the coordinate mismatch.
    * **Progress Analysis:** See which walls are built, missing, or incomplete.
    * **AI Report:** Generate an executive summary with DeepSeek.

## ⚠️ Note on Alignment
The sample PLY file simulates a real-world scenario where scanner coordinates do not match the BIM global coordinates. This is intentional to showcase the **Hybrid Brute Force Alignment** algorithm implemented in the backend.

---
*Created for the Google AI Studio - Vibe Coding with Gemini 3 Pro Hackathon.*
