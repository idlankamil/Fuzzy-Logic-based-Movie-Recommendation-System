# 🎬 Fuzzy Movie Recommender
A movie recommendation system built with Fuzzy Inference and hierarchical clustering in Python.
Combines Fuzzy C-Means clustering for success scoring with a Mamdani FIS to rank movies
based on how well they match your genre preferences.

# ✨ Technologies
* `Python`
* `scikit-fuzzy`
* `scikit-learn`
* `pandas`
* `matplotlib`
* `Google Colab`

# 🚀 Features
* Two-level Fuzzy C-Means clustering to categorize movies as Blockbuster, Successful, or Unsuccessful
* Cosine similarity-based genre relevance scoring against user preferences
* Mamdani FIS with six fuzzy rules combining success score and relevance into a final recommendation score
* 3D control surface visualization of the fuzzy inference output
* PCA projection to visually inspect cluster separation

# 📍 The Process
Most recommendation systems just sort by ratings and call it done. A 9.0 IMDb war documentary
shouldn't be recommended to someone who only watches comedy and horror. So I wanted to build
something that thinks about two things at once: how successful is this movie, and does it
actually match what you like?

The system first groups all movies into three categories: Blockbuster, Successful, and
Unsuccessful, based on ratings, votes, and availability. Then it scores each movie against
your favourite genres. Both scores get fed into a fuzzy logic engine that reasons like a human
would: great movie that matches your taste scores high, popular movie that doesn't match gets
pushed down. It was a fun way to build a recommender that actually thinks about taste instead
of just sorting by popularity..

# 🚦 Running the Project
1. Clone the repository
2. Upload `cleaned_movie_dataset.csv` to your Colab environment
3. Install dependencies: `pip install scikit-fuzzy pandas scikit-learn matplotlib`
4. Run all cells sequentially in Google Colab
5. Update `user_genres` in the recommendation section to your preferred genres
