# श्रीराधाकृष्ण: शरणम् — Universal Android APK Builder (Repo-Ready Package)

This package is pre-configured to drop directly into your existing GitHub repository:
`https://github.com/Shriradhakrishnasharnam/Shriradhakrishna-Naam-Jaap-Sadhana`

## What's Updated
- **Auto-Syncs Your Hosted HTML:** Every time you push changes to your hosted root HTML file (`index.html` or `naam_jaap_pwa.html`), GitHub Actions automatically copies it into `app/src/main/assets/index.html` before compiling the APK.
- **Safe to Extract:** Uses `README_APK_BUILD.md` so it will not overwrite your existing `README.md` or hosted HTML file.
- **Universal Auto-Fit:** Works on Android smartphones, Android tablets (portrait & landscape), foldables, and Chromebooks/Googlebooks with native Screen Wake Lock (`FLAG_KEEP_SCREEN_ON`) and native image upload/pan-zoom support.

## Quick Setup (Termux / Git)
```bash
git clone https://github.com/Shriradhakrishnasharnam/Shriradhakrishna-Naam-Jaap-Sadhana.git
cd Shriradhakrishna-Naam-Jaap-Sadhana
unzip -o ~/Download/ShriRadhaKrishna_NaamJaap_APK_Project_Updated.zip -d .
git add .
git commit -m "Add Universal Android APK project with auto-sync workflow"
git push origin main
```

## Download Your APK
1. Open the **Actions** tab in your repository.
2. Click the latest **Build Universal Android APK** run.
3. Download **`ShriRadhaKrishna-NaamJaap-Universal-APK`** under **Artifacts**, unzip, and install `ShriRadhaKrishna-NaamJaap-Universal.apk`.
