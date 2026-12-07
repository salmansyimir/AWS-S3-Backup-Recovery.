
# Project 9: AWS S3 Backup & Recovery

## 📌 Project Overview
This project demonstrates how to protect data stored in Amazon S3 using Versioning and Lifecycle Management.

The objective is to understand how AWS can help prevent accidental data loss and recover previous versions of files.

## 🎯 Project Objectives
- Enable S3 Bucket Versioning.
- Understand how S3 stores multiple versions of objects.
- Configure S3 Lifecycle Rules.
- Simulate accidental file deletion and overwriting.
- Recover previous versions of files.
- Understand basic S3 data protection strategies.

## 🛠️ AWS Services Used
- Amazon S3
- S3 Versioning
- S3 Lifecycle Management

## 🏗️ Architecture
1. Create an S3 bucket.
2. Enable Bucket Versioning.
3. Upload a sample file.
4. Modify the file and upload it again.
5. Verify that S3 retains previous versions.
6. Simulate accidental deletion.
7. Recover the original file using its previous version.
8. Configure Lifecycle Rules to manage older object versions.

## 🔧 Implementation Steps

### 1. Create an S3 Bucket
- Create a new S3 bucket.
- Use a globally unique bucket name.
- Keep the bucket private.

### 2. Enable S3 Versioning
- Navigate to the bucket Properties.
- Enable Bucket Versioning.
- Save the changes.

### 3. Upload and Modify Files
- Upload a sample file.
- Modify its contents.
- Upload the modified file using the same filename.
- Verify that multiple object versions exist.

### 4. Test File Recovery
- Enable Show Versions in the S3 Objects section.
- Delete the current object to simulate accidental deletion.
- Locate the previous version.
- Restore the original file.

### 5. Configure Lifecycle Management
- Create an S3 Lifecycle Rule.
- Configure rules to manage noncurrent object versions.
- Review how lifecycle policies help control storage usage.

## 📚 Key Concepts Learned
- S3 Bucket Versioning
- Object Version IDs
- Delete Markers
- Data Recovery
- S3 Lifecycle Rules
- Noncurrent Object Versions
- Cloud Storage Data Protection

## 💡 Key Takeaways
- S3 Versioning helps recover files that are accidentally deleted or overwritten.
- Each object version is stored separately.
- Delete operations in versioning-enabled buckets typically create delete markers.
- Lifecycle Rules help automate object retention and storage management.
- Older object versions can increase storage costs.

## 💰 Cost Management
- Used a private S3 bucket.
- Avoided unnecessary storage uploads.
- Reviewed Lifecycle Management to understand storage optimization.
- Deleted test resources after completing the project.

## 📸 Screenshots
Screenshots of the following configurations and tests:

1. S3 Bucket Configuration
2. Versioning Enabled
3. Multiple Object Versions
4. File Recovery Demonstration
5. Lifecycle Rule Configuration

## 🚀 Conclusion
Successfully explored Amazon S3 data protection using Versioning and Lifecycle Management.

This project provided practical experience with object version control, accidental deletion recovery, and automated storage management.
