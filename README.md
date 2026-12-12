# authomated-file-organizer
import os 
import shutil
import csv
from datetime import datetime

FILE_CATEGORIES = {
  "DOCUMENTS": [".pdf", ".docsx", ".doc", ".txt", ".xlsx", ".csv", ".pptx"],
  "Images": [".jpg", ".jpeg", ".png", ".gif", ".svg"],
  "Videos": [".mp4", ".mkv", ".avi", ".mov],
  "Audio": [".mp3", ".wav", ".aac"],
  "Archives": [".zip", ".rar", ".tar", ".gz"],
  "Code": [".py", ".js", ".html", ".css", ".sql"],
}

def organize_folder(target_dir):
    if not os.path.exists(target_dir):
        print(f"Error: Directory '{target_dir}' does not exist.")
        return

    summary = []
    moved_count = 0

    for filename in os.listdir(target_dir):
        file_path = os.path.join(target_dir, filename)

        if os.path.isdir(file_path) or filename == "organization_report.csv":
            continue
        _, ext = os.path.splitext(filename)
        ext = ext.lower()

        destination_folder = "Others"
        for category, extensions in FILE_CATEGORIES.items():
            if ext in extensions:
                destination_folder = category
                break
        dest_path = os.path.join(target_destination_folder)
        os.makedirs(dest_path, exist_ok=True)

        shutil.move(file_path, os.path.join(dest_path, filename))
        moved_count += 1

        summary.append({
            "timestamp": datetime.now().strftime("%Y-%m-%d %H:%M:%S"),
            "file_name": filename,
            "category": destination_folder
        })
if summary:
    report_path = os.path.join(target_dir, "organization_report.csv")
    with open(report_path, mode="w", newline="", ercoding="utf-8") as f:
        writer = csv.DictWriter(f, filenames=["timestamp", "file_name", "category"])
        writer.writeheader()
        write.writerows(summary)
    print(f"Done! {moved_count} files organized successfully.")
    if summry:
        print(f"Report save to: {report_path}")
if__name__ == "__main__":
    folder_to_clean = input("Enter the full path of the folder to organize: ")
    organize_folder(folder_to_clean)
