One of the main quality-of-life features of Instructor Pilot is the ability to detect the student associated with each scanned submission in a matter of a few seconds. This article describes how this is possible by recognizing handwritten IDs.
<p align="center">
<img title="identify_workflow_ui" src="https://github.com/user-attachments/assets/44043cd0-7d21-4177-bd25-7244b953f2ff" width="50%">
</p>

# Workflow

Below is a flowchart of the identification pipeline.
<p align="center">
<img title="identify_workflow_flowchart" src="https://github.com/user-attachments/assets/f4290d86-3815-4d93-8ca0-e04c6ae3e738" width="50%">
</p>

## Opening the PDFs

Counter-intuitively, converting the PDFs to images and cropping them is the bottleneck of the identification pipeline. We utilize the python PDF library `pymupdf` to handle all PDF-related IO. In our testing, the creation of `multiprocessing` pools helps speed up this process by at least a factor of 2x.

## Detection of the row table containing the handwritten ID

The problem of detecting a row of N connected cells containing the N handwritten digits lies in the general domain of [table detection](https://paperswithcode.com/task/table-detection). We choose to avoid requiring a template PDF, which would make the detection trivial, in order to maximize the generality of the pipeline and the ease of use for the end user. Our approach makes the following assumption:

> **The row of cells is a closed contour that has 2 long, mostly horizontal lines and 2 short, mostly vertical lines. No larger contour with these properties exists in the region of interest.**

Therefore, one needs to avoid adding rectangular contours with similar aspect ratio and size close to the ID input. By default, the region of interest (i.e. crop box) is defined to be the top 25%, left 50% of the page, but the user interface allows to choose any rectangular crop box - even separate regions for each page.

## Extracting the digit images

We can divide now the contour into N cells to extract the digit images. Before doing so however, it is helpful to remove the inner and outer borders of the table. One has to be careful however, especially when removing the vertical lines. For example, if the handwritten digit is the digit "9", there is a danger to accidentally confuse the mostly vertical right side of the digit with a cell border, and if removed the digit could start resembling the digit "0". Thus, we decide to be very conservative and remove only the outermost portions of the borders at this stage. We take additional actions regarding the borders during preprocessing and vision model training. 
