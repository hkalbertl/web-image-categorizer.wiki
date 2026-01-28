As of v0.3.0, WIC supports both the FileLu Developer API and the S5 object storage API for saving images. You can also connect to any AWS S3–compatible storage provider. Use the table below to compare the differences:

| Feature              | FileLu Developer API      | FileLu S5 API                        | AWS S3 Compatible API           |
|----------------------|---------------------------|---------------------------------------|---------------------------------|
| **Provider**         | FileLu only               | FileLu only                           | Any S3-compatible provider      |
| **Authentication**   | Single FileLu API Key     | FileLu Access Key + Secret Key        | Access Key ID + Secret Key      |
| **Performance**      | Optimized for FileLu      | Standard S3 protocol                  | Depends on provider             |
| **Accessibility**    | Full access to all files  | Limited to folders enabled for S5 API | Depends on provider             |
| **Best Use Case**    | Easiest option for FileLu | Integrates with S3-compatible tools   | For users with existing S3 storage |

> **Note:** FileLu free accounts are limited to turn only **ONE** folder as an S5 bucket.

## Potential Request Overheads

Because of the FileLu Developer API design, there is no single "direct upload" call. Instead, several requests are required to resolve the folder path before saving a file. For example, uploading an image to `/path/to/save/image.jpg` involves:

**FileLu Developer API**
1. List the subfolders of the root folder to get the folder ID for `path`.  
2. List the subfolders of `path` to get the folder ID for `to`.  
3. List the subfolders of `to` to get the folder ID for `save`.  
4. If the `save` folder does not exist, create it under `to` and use the returned folder ID.  
5. Start an upload session.  
6. Upload the file (initially saved at the root level) and receive a file code.  
7. Move the uploaded file to the correct folder (`/path/to/save`) by associating it with the folder ID.  

**FileLu S5 / AWS S3 Compatible API**  
- A single `PUT` request uploads the file directly to the full destination path.  
- Missing folders are created automatically by the server.  

> **Note:** While the FileLu Developer API provides the best compatibility with FileLu, uploads may take longer when saving files into deeper folder structures because of the extra folder resolution steps.

## Tested AWS S3 Compatible Providers
| Providers         | S3 Region      | S3 URL Style     | Status                        |
|-------------------|----------------|------------------|-------------------------------|
| [Backblaze B2](https://www.backblaze.com/cloud-storage) | (Optional) | Virtual Host | ✅ Working |
| [iDrive e2](https://www.idrive.com/s3-storage-e2/) | (Optional) | Virtual Host | ✅ Working |
| [Cloudflare R2](https://www.cloudflare.com/developer-platform/products/r2/) | "auto" | Virtual Host / Path | ❌ Not working<br/>Tried both styles, persistent SignatureDoesNotMatch error in browser |
| [Tebi](https://tebi.io/) | (Optional) | Virtual Host | ✅ Working<br/>**Warning:** Tebi will be shut down on March 31, 2026 |

> **Note:** Assume CORS is configured to allow uploads from any origin.
