# Use S3 images in the EC2 Tic-Tac-Toe app

This guide copies two pictures from Windows, uploads them to S3 through an EC2 instance with AWS CLI access, and configures the app running on a separate EC2 instance to display them.

The app expects these S3 object names:

- `images/x.png` for X
- `images/o.png` for O

Save the pictures in `C:\Users\alber\Downloads\ttt-images` as `x.png` and `o.png`. In this example, the white kitten is X and the long-haired cat is O. The S3 bucket must allow browser read access to the `images/` objects over HTTPS; this bucket has already been set up that way.

## Open three Git Bash windows

Open Git Bash three times from the Windows Start menu:

1. **Window 1:** connect to the EC2 instance running the app.
2. **Window 2:** connect to the EC2 instance that has AWS CLI access to the S3 bucket.
3. **Window 3:** stay on Windows and copy the pictures from Downloads to the AWS CLI instance.

In the commands below, replace `APP_EC2_PUBLIC_DNS` and `S3_EC2_PUBLIC_DNS` with the Public IPv4 DNS names shown for those instances in the EC2 console. Keep the `ubuntu@` prefix.

## 1. Connect to the app EC2 instance (Window 1)

```bash
ssh -i ~/.ssh/tech613-albertina-aws-key.pem ubuntu@APP_EC2_PUBLIC_DNS
```

This opens a shell on the EC2 instance running the game.

## 2. Connect to the AWS CLI EC2 instance (Window 2)

```bash
ssh -i ~/.ssh/tech613-albertina-aws-key.pem ubuntu@S3_EC2_PUBLIC_DNS
```

This opens a shell on the EC2 instance that can upload files to S3.

## 3. Copy the pictures from Windows (Window 3)

Run these commands from the third Git Bash window:

```bash
scp -i ~/.ssh/tech613-albertina-aws-key.pem \
  /c/Users/alber/Downloads/ttt-images/x.png \
  ubuntu@S3_EC2_PUBLIC_DNS:/tmp/x.png

scp -i ~/.ssh/tech613-albertina-aws-key.pem \
  /c/Users/alber/Downloads/ttt-images/o.png \
  ubuntu@S3_EC2_PUBLIC_DNS:/tmp/o.png
```

`scp` copies each picture from Windows to the AWS CLI instance. If your Windows username or download folder differs, update the source paths. Replace `S3_EC2_PUBLIC_DNS` with that instance's public DNS name.

## 4. Upload the pictures to S3 (Window 2)

Return to Window 2, where the prompt starts with `ubuntu@...`, and run:

```bash
aws s3 cp /tmp/x.png s3://tech613-albertina-first-bucket/images/x.png --content-type image/png --cache-control max-age=0
aws s3 cp /tmp/o.png s3://tech613-albertina-first-bucket/images/o.png --content-type image/png --cache-control max-age=0
aws s3 ls s3://tech613-albertina-first-bucket/images/
```

These commands upload the pictures and replace any older files with the same names. The last command lists the files now in S3.

Check that each image can be read over HTTPS. Both commands should return `HTTP/1.1 200 OK`:

```bash
curl -I https://tech613-albertina-first-bucket.s3.eu-west-1.amazonaws.com/images/x.png
curl -I https://tech613-albertina-first-bucket.s3.eu-west-1.amazonaws.com/images/o.png
```

## 5. Configure the app EC2 instance to use S3 (Window 1)

In Window 1, run:

```bash
cd ~/app
export USE_MARKER_IMAGES=true
export MARKER_IMAGES_PATH='https://tech613-albertina-first-bucket.s3.eu-west-1.amazonaws.com/images'
pm2 restart tic --update-env
pm2 save
```

These settings tell the PM2 app to load X and O from S3. The process name `tic` matches this example; if yours is different, check it with `pm2 list` and use that name in the restart command. `pm2 save` keeps the current app setup when PM2 restores saved processes.

To confirm the app received the settings, run:

```bash
curl -s http://localhost:3000 | grep -E 'use-marker-images|marker-images-path'
```

The output should show image mode set to `true` and the S3 URL.

## 6. View the updated game

Open the usual URL for the app EC2 instance and hard-refresh the page with **Ctrl+F5**. The browser loads the pictures directly from S3.

When changing pictures later, upload new files with the same names in Step 4, then hard-refresh the game page. You do not need to restart PM2 if its S3 image settings are already in place.
