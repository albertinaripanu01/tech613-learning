# Use S3 images in the local Tic-Tac-Toe app

This guide copies two images from a Windows computer to an EC2 instance, uploads them to S3, and explains how to stop the local app.

The app expects these S3 object names:

- `images/x.png` for X
- `images/o.png` for O

Save the two pictures on your Windows computer as `x.png` and `o.png` in `C:\Users\alber\Downloads\ttt-images`. In this example, the white kitten is X and the long-haired cat is O. The S3 bucket must allow browser read access to the `images/` objects over HTTPS; this bucket has already been set up that way.

## 1. Open two Git Bash windows

Open Git Bash twice from the Windows Start menu. Use the first window to connect to EC2. Keep the second window on Windows so it can send the pictures.

## 2. Connect to EC2 in Git Bash window 1

Run:

```bash
cd ~/.ssh
ssh -i tech613-albertina-aws-key.pem ubuntu@ec2-34-242-232-42.eu-west-1.compute.amazonaws.com
```

This opens a shell on the EC2 instance. Keep this window open. If the instance's public DNS name has changed, replace the example name with the current **Public IPv4 DNS** shown in the EC2 console.

## 3. Copy the pictures in Git Bash window 2

Run these commands from the second Git Bash window:

```bash
scp -i ~/.ssh/tech613-albertina-aws-key.pem \
  /c/Users/alber/Downloads/ttt-images/x.png \
  ubuntu@ec2-34-242-232-42.eu-west-1.compute.amazonaws.com:/tmp/x.png

scp -i ~/.ssh/tech613-albertina-aws-key.pem \
  /c/Users/alber/Downloads/ttt-images/o.png \
  ubuntu@ec2-34-242-232-42.eu-west-1.compute.amazonaws.com:/tmp/o.png
```

`scp` copies each picture from Windows to the EC2 instance. If your Windows username or download folder is different, update the source paths. If the EC2 public DNS changed, update both destination names too.

## 4. Upload the pictures to S3 from Git Bash window 1

Return to the first window, where the prompt starts with `ubuntu@...`, then run:

```bash
aws s3 cp /tmp/x.png s3://tech613-albertina-first-bucket/images/x.png --content-type image/png --cache-control max-age=0
aws s3 cp /tmp/o.png s3://tech613-albertina-first-bucket/images/o.png --content-type image/png --cache-control max-age=0
aws s3 ls s3://tech613-albertina-first-bucket/images/
```

The `aws s3 cp` commands upload the files and replace any older files with the same names. The last command lists the images now stored in S3.

Check that a browser can read each image. Both commands should return `HTTP/1.1 200 OK`:

```bash
curl -I https://tech613-albertina-first-bucket.s3.eu-west-1.amazonaws.com/images/x.png
curl -I https://tech613-albertina-first-bucket.s3.eu-west-1.amazonaws.com/images/o.png
```

## 5. Stop the local app from PowerShell

To open PowerShell, open the Windows Start menu, type **PowerShell**, and select it.

If `npm start` is running in a PowerShell window, select that window and press **Ctrl+C**. This stops the app and returns the prompt.

If you cannot find the window, check which process is using port `3001`:

```powershell
$listener = Get-NetTCPConnection -LocalPort 3001 -State Listen -ErrorAction SilentlyContinue | Select-Object -First 1
if ($listener) {
  $appPid = $listener.OwningProcess
  Get-Process -Id $appPid
} else {
  Write-Output "Nothing is listening on port 3001."
}
```

If the process shown is the Tic-Tac-Toe Node app, stop it with:

```powershell
Stop-Process -Id $appPid
```

Refresh the local game page after replacing the images. Use **Ctrl+F5** to make the browser reload the pictures from S3.
