# Youtube-videos-views-prediction-system
Trained models to predict a YouTube video’s view count given textual input and results of previous videos.
Results show that incorporating textual data clearly improves the models performance (0.9 log-MAE to 0.65 log-MAE on validation set).

The project consists of 5 Python notebooks.
Descriptions and Online_youtube are made to be downloadable and usable directly, as they download material from Google Drive.
The others contain training logic and database creation, so they are mainly for visualization purposes.

Youtube_scraping: Contains the main logic for creating the database of YouTube videos. It uses the YouTube API to download data and create a CSV file to store it.

Youtube_model: Core part of the project. Here the main model is trained, which predicts a video’s views using its title, and the last 5 videos’ titles, views, and numerical data.
Textual data is handled through a DistilBERT-cased model (video titles are case-sensitive). The model is trained first on fixed embeddings, then fine-tuning is performed for the backbone + head model.
Also contains data analysis regarding the performance of the trained model, and a section to try the model on custom examples.

Online_youtube: This notebook is usable directly, downloads the model from Drive, and lets the user try it on custom examples.

Descriptions: Also usable directly. Allows the user to download the database from Drive and try the description-polishing logic employed to train the last model.

Youtube_desc_model: In this notebook, a new model is trained using both video titles and descriptions, with two different instances of DistilBERT. This allows them to be fine-tuned separately to capture different features for titles and description data.

Note: The libraries have some compatibility issues (mainly check tf_keras and transformers). To run everything smoothly, I recommend the following versions:

TensorFlow: 2.18.0

Transformers: 4.48.0.dev0

tf_keras: 2.18.0

NumPy: 1.26.4

Pandas: 2.2.2
