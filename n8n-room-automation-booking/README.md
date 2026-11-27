# Room Booking Automation using n8n and Airtable

## About the Project
This project automates room booking data collection using n8n and Airtable.

Users can submit their name and select their preferred room type through a form. The submitted details are automatically saved in Airtable.

## Technologies Used
- n8n
- Airtable

## How It Works
1. User opens the room booking form.
2. Enters their name.
3. Selects a room type.
4. Submits the form.
5. n8n automatically saves the details in Airtable.

## Room Types
- Single Room
- Double Room
- Luxury Type

## Key Learnings
- Creating workflows in n8n.
- Working with form triggers.
- Integrating Airtable.
- Automating data storage.

## How to Use
1. Import the workflow JSON into n8n.
2. Connect your own Airtable account.
3. Select your Airtable Base and Table.
4. Publish the workflow.
5. Open the Production URL and submit the form.

---

## 2. Airtable Records to Text File Automation

Extended the project by creating another workflow using n8n to automatically retrieve Airtable records and save them as a text file.

### Workflow Overview

The workflow consists of four nodes:

1. **Schedule Trigger** – Automatically triggers the workflow every minute.
2. **Search Records (Airtable)** – Retrieves records from the Airtable table.
3. **Convert to File** – Converts the retrieved data into a text file.
4. **Read/Write Files from Disk** – Saves the generated text file locally.

### Workflow Architecture

Schedule Trigger → Search Records → Convert to File → Read/Write Files from Disk

### Technologies Used
- n8n
- Airtable
- Docker Desktop
- Docker Compose

### Key Learnings
- Integrating Airtable with n8n.
- Automating scheduled workflows.
- Working with binary data in n8n.
- Converting Airtable records into text files.
- Understanding Docker volumes and file system access.
- Writing files inside Docker containers using mapped directories.

### Testing

Successfully executed the workflow and generated a text file containing the retrieved Airtable data.

**Status:** Successfully implemented and tested. ✅

### Project Files

| File | Description |
|---|---|
| `Airtable.json` | Original room booking automation workflow |
| `updated_workflow.json` | Airtable records to text file automation |
| `README.md` | Project documentation |
| `workflow.png` | Original workflow screenshot |
| `modified.png` | Updated workflow screenshot |


## Future Improvements
- Explore AI integrations with n8n.
- Build intelligent automation workflows.
- Integrate AI APIs into web applications.

## Security
API keys and credentials are not included in this repository. Configure your own credentials before running the workflow.


## Author
Ammulu Vastupula

[GitHub](https://github.com/Ammulu-unique)
