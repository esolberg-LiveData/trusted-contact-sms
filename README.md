# Trusted Contact SMS Demo

A demo website that allows visitors to add "LiveData" as a contact to their phone with a single tap.

## Purpose

This project demonstrates how businesses can help customers save their contact information using the vCard (.vcf) standard. When visitors tap the "Subscribe to Updates" button, the LiveData contact is added to their phone.

## Contact Information

- **Company:** LiveData
- **Phone:** 877-997-6900
- **Address:** 1770 Massachusetts Avenue, Suite 324, Cambridge, Massachusetts 02140

## How It Works

1. User visits the website on their phone
2. User taps "Subscribe to Updates"
3. Phone downloads/opens the vCard file
4. User confirms adding the contact
5. LiveData is now saved in their contacts

## Files

| File | Description |
|------|-------------|
| `index.html` | Landing page with button and platform-specific instructions |
| `livedata.vcf` | vCard 3.0 file with contact information |
| `.nojekyll` | Disables Jekyll processing for GitHub Pages |

## Local Testing

1. Clone the repository
2. Open `index.html` in a web browser
3. Click the button to test the vCard download

For mobile testing, use a local server:
```bash
# Python 3
python -m http.server 8000

# Then visit http://localhost:8000 on your phone (same network)
```

## GitHub Pages Deployment

1. Push this repository to GitHub
2. Go to **Settings > Pages**
3. Under "Build and deployment":
   - Source: "Deploy from a branch"
   - Branch: `master` (or `main`), folder: `/ (root)`
4. Click Save
5. Wait 1-2 minutes for deployment
6. Access at: `https://<username>.github.io/trusted-contact-sms/`

## Platform Behavior

### iOS (Safari)
- Tapping the button shows a contact preview
- User must scroll down and tap "Create New Contact" to save
- The "Done" button does NOT save the contact

### Android (Chrome)
- Tapping the button downloads the .vcf file
- User taps the download notification
- Contacts app opens with import dialog
- User taps "Save" to confirm

### Desktop
- Button downloads the .vcf file
- User opens the file with their contacts application

## Use Cases

This approach is ideal for:
- Hospitals sending SMS updates to family members
- Businesses wanting customers to save their number
- Any organization sending important notifications via SMS

When recipients have the sender saved as a contact, they are more likely to read and trust the messages.
