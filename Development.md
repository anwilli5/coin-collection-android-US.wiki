## Helpful Links

Coding Standard: https://source.android.com/source/code-style.html

Commit Message Format: http://tbaggery.com/2008/04/19/a-note-about-git-commit-messages.html

## Publishing to Google Play Store
Follow these steps:
https://developer.android.com/distribute/best-practices/launch/launch-checklist

## Publishing to Amazon App Store
Test app by uploading here:
https://developer.amazon.com/app-testing-service

Follow these steps:
https://developer.amazon.com/docs/app-submission/submitting-apps-to-amazon-appstore.html

Updating app steps:
https://developer.amazon.com/docs/app-submission/update-published-app.html

NOTE: Must change package to com.spencerpages.amazon before building
- Change directory structure to com.spencerpages.amazon (use refactor tool)
- Replace in path all uses of com.spencerpages.R to com.spencerpages.amazon.R
- Replace in path all uses of com.spencerpages.BuildConfig to com.spencerpages.amazon.BuildConfig