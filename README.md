# Seigrtronics Installation Manager

Get, install and update [Seigrtronics](https://seigr.net/seigrtronics.html) plug-ins from one place.

Your plug-ins and licences belong to your account. Sign in on a computer, press **Install**, and the licence is put in place for you.

**[Download the latest version](https://github.com/Seigr-lab/Seigrtronics-Installation-Manager/releases/latest)**

## What you need

- Windows 10 or 11, 64-bit
- About 100 MB of free space, and more for the plug-ins
- An internet connection to sign in, buy, install and update
- A music program that loads VST3 plug-ins

Mac and Linux are not supported yet.

## Install it

1. Download `Seigrtronics_Installation_Manager_<version>_setup.exe` from the latest release.
2. Check the file, as shown below.
3. Open it. It installs for you only, so Windows asks for no administrator password.

Windows may say that it protected your PC, because the setup has no publisher certificate yet. If the check below gives the right number, choose **More info**, then **Run anyway**.

### Check the file

Every release shows the SHA-256 of its setup. [The Seigrtronics page](https://seigr.net/seigrtronics.html) shows the one of the current version too. Open PowerShell in the folder you downloaded to and run:

```powershell
Get-FileHash .\Seigrtronics_Installation_Manager_*_setup.exe
```

The number must be the same in all three places. Capital and small letters make no difference. If it is not the same, do not open the file.

## Use it

1. **Sign in.** Type your e-mail address, then the code we send to it. There is no password. The first time, this makes your account.
2. **Save your recovery key.** It gets you back into your account if you can no longer read your e-mail. It is shown once.
3. **Choose a plug-in** under **All plug-ins**. You pay on Stripe's page in your browser. Sales are final: we do not refund plug-ins.
4. **Press Install.** Windows asks for permission, because plug-ins go in a folder all programs share.

If you have a licence code, press **Add a licence code** instead of paying.

### Your computers

Each licence works on three computers. Free one you no longer use and its place is there for another. You can do this three times a year for each plug-in.

### Updates

The Installation Manager tells you when there is a new version of itself or of a plug-in. It only opens installers that carry the Seigrtronics signature.

## What we keep about you

- Your e-mail address, encrypted. If you change it, we keep the old one for two weeks, so that you can undo the change if somebody else made it. After that it is deleted the next time you use the Installation Manager.
- The names Windows gives your computers, and when each signed in and was last used.
- For each plug-in, a number that stands for the computer it is licensed on.
- Your licences and purchases, with what you agreed to when you bought, and when.
- If you bought a release on Bandcamp that comes with plug-ins: the number of that purchase. We take it and your e-mail address from Bandcamp's list of our sales, to give you your licence.
- If you are a tester: the day you got your seat, and the music program you named.
- What you tell us under **Help and feedback**: your words and picture, the versions and the music program shown there before you send, and our answers. We quote you only if you said that we may.

We never see your card. You can save a copy of what we keep, or remove your account, in the Installation Manager.

## Remove it

Open Windows Settings, then **Apps**, then **Installed apps**, and remove **Seigrtronics Installation Manager**. The plug-ins you installed stay.

## Help

In the Installation Manager, press **Help and feedback**. Only we read what you send there.

If you cannot sign in or install it, [open an issue](https://github.com/Seigr-lab/Seigrtronics-Installation-Manager/issues). Issues are public, so never write your e-mail address, a licence code or your recovery key there.

## Licence

© 2026 Seigrtronics. This repository holds the finished program, not its source code. The open source parts it carries, and their licences, are in [Open source licences.txt](Open%20source%20licences.txt).
