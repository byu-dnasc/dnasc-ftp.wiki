The first step for sending files to an SFTP server is to log in to the server. You need three things to log in to an SFTP server:
- username
- server URL (e.g. sftp.example.com)
- private key file

## Private keys
A private key is essentially just a cryptic string of characters, kind of like a password. Private keys should be stored in a file, but you may also receive a private key as plain text via services like 1password.com. In this case, you can copy and paste the private key text into a file.

## Using a private key file belonging to another user
Multiple users on the supercomputer should be able to share the same private key. However, this only works if each user has their own copy of the file. This is because of the permissions requirement mentioned below. If you want someone else to use a private key file you uploaded, you can copy it into the DNASC group files. Once in the shared space, another member of the DNASC supercomputing group can make their own copy and follow the steps below to adjust the permissions.

## Getting a private key
If there is not already a private key file available, you will need to get a new one. The administrator of the server you are sending the files to must provide you will a username, private key, and the server URL. Since DNASC files show up on the supercomputer, you will need to log in to the supercomputer to send those files. Once you have received a private key file, you will need to upload it to the supercomputer.

### Private key file formats
Not all private keys are formatted the same way. For using SFTP clients like the Linux `sftp` CLI, the PPK format is not supported.
#### Converting `.ppk` to `.openssh`
You can convert a private key file from `.ppk` to `.openssh` on your windows PC using `PuTTYgen`. Here are the steps:

1. Open PuTTYgen. It's a utility that comes with the windows download of PuTTY, which is available for download from the Microsoft Store.
2. Click 'load' to load the `.ppk` file.
3. From the menu bar (the bar along the top), click 'Conversions', then choose 'Export SSH key (force new
file format)'.
4. Choose 'Yes' when prompted to generate key file without a passphrase. If passphrase is somehow required, you can provide one in the main window, then redo step 3.
5. Provide a name and location to save the new OpenSSH-style private key file.

## Private key permissions
An SFTP server will usually reject you if your private key's file permissions are too lax. Therefore, after uploading a private key file to the supercomputer, you will need to change the file's permissions. To do this, run `chmod 600 private_key_file`, but replace `private_key_file` with your file.

## Logging into the SFTP server

`sftp -i private_key_file username@sftp_server_url`

If there is a passphrase associated with this private key, you will be prompted to enter the passphrase.

As long as the username and private key are valid, you should be in.