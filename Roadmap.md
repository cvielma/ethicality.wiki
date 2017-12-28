Since this is (so far) a personal project done on my free time, I need to be very efficient on the time spent on new features. So here's a basic roadmap on how I see the development.

# MVP
MVP should be the point to measure if this is a viable project. Features are feasible on time constraints and it adds value. On completion of the MVP stage, it can:
* Be shown to friends and acquaintances for feedback.
* Accept external contributions.
* Consider how serious of investment can do in the future (release to App/Play Stores, hire AWS or Heroku, etc).
## Milestones
- **Basic UI that allows the user to search for a company.**
- **Initial dataset with real companies**
  - Can be based on Fortune 500 or maybe Fortune 50. 
  - At least partially automated (core company information is extracted automatically from Internet, but might require some manual curation, with the aim to fully automate it).
  - Companies profiles have categories for the issues/highlights.
  - Data can fit offline
- **App can work offline:** so no need to deploy to the cloud yet.
- **UI is easily configurable:** besides CSS, the company profile should be easily changed. It might happen really often so it needs to be flexible.

# Development
If proven valuable, we proceed with Development. The aim of this stage is to make it more robust and valuable for a wider audience.

## Milestones
- **Improved search:** Results are very accurate or it easily provides the user with a list of options.
- **Larger dataset:** At least all Fortune Global 500 companies should be in. Preferably Fortune 2000 or more (https://www.forbes.com/global2000/list/5/#tab:overall)
- **Nicer UI**: at this point we should have a minimalistic but nice UI that doesn't look prototypish. Also a good app logo.
- **Security**: So far it will have just one input field and api endpoint, but make it secure. I don't want to be paying a cloud provider more money due to a hack.

# Release
At this stage the app should look simple but is stable and useful. After this stage, basically the app is live for the world to see. 

Hopefully we will be able to run it on a free-tier from a cloud provider. If it becomes really successful then we would need to do a economic consideration. 

## Milestones
- **Release**: 
  - Have a stable development cycle and deployment to cloud provider.
  - Have basic monitoring (for billing, but also impact).
  - Release to App/Play Store
  - Announce it.
  - Reach out to companies that might be interested in the App or an adaptation of it (RankABrand, EthicalConsumer, the GoodGuide and similar).
- **Robust testing**: 
  - App has been tested in multiple devices to confirm it will work on many modern devices.

# Additional Features
These are features I have in mind but will probably add once the child is out there we might get more knowledge and ability to improve it.
- **Barcode Search:** Users could scan products and the app will show them the company profile.
- **Automatic Classification of Companies:**: develop a way to automatically ingest company data and using ML determine a score based on updated data. 
- **Personalization:** Users can define what are the categories they are more interested in and the app will value the company from the eyes of the user (for example, if users are ok with companies testing on animals, but not that much on labor wages issues). 
- **A/B testing:** Be able to test new features in live!