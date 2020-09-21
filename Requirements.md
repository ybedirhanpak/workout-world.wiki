## Glossary
* **User** : The user, registered to the system in order to use functionalities.
* **Exercise** : Smallest unit of a training. e.g "Diamond Pushup".
* **Progression** : A pack of exercises which goes from easy to hard. e.g "Pushup Progression"
* **Workout** : A pack of exercises and progressions, which constructs a user's daily routine. e.g. "Recommended Routine." 
* **Training** : Execution of a workout, stores additional information such as date, total time. e.g. "21.05.2020 15:00 Routine Training."

## 1. Functional Requirements
### 1.1. User Requirements
* #### 1.1.1. Account
  * **1.1.1.1.** User shall be able to create an account. 
  * **1.1.1.2.** User must accept terms and conditions to register.
  * **1.1.1.3.** User must provide email, username, password.
  * **1.1.1.4.** User can provide full name, age, weight, profile photo, bio description. 
  * **1.1.1.5.** User can change visibility of her profile. If stated public, non followers can see profile information; if stated private, only followers can see profile information.
  * **1.1.1.6.** User shall be able to login via username / email and password.
* #### 1.1.2. Relationships
  * **1.1.2.1.** User shall be able to follow/unfollow other users.
  * **1.1.2.2.** User shall be able to view other public users' profiles.
  * **1.1.2.3.** User shall be able to view followed users' profiles.
  * **1.1.2.4.** User shall be able to search other users. 
* #### 1.1.3. Workout
  * **1.1.3.1.** User shall be able to create/edit/delete her workouts.
  * **1.1.3.2.** User must provide name to her workouts.
  * **1.1.3.3.** User shall be able to provide image, difficulty, category, estimated time to her workouts.
  * **1.1.3.4.** User must add sets, reps and rep type to progressions and exercises in her workouts.
  * **1.1.3.4.** User must add weight (if weighted) to exercises in her workouts.
  * **1.1.3.5.** User shall be able add progressions from hers and other users' progressions to her workouts.
  * **1.1.3.6.** User shall be able add exercises from hers and other users' exercises to her workouts.
  * **1.1.3.7.** User shall be able to change a workout to be public or private.
  * **1.1.3.8.** User shall be able to change a workout to be copyable or not.
  * **1.1.3.9.** User shall be able to search workouts.
* #### 1.1.4. Progression
  * **1.1.4.1.** User shall be able to create/edit/delete her progressions.
  * **1.1.4.2.** User must provide name to her progressions.
  * **1.1.4.3.** User shall be able to provide image, YouTube link, difficulty for her progressions.
  * **1.1.4.4.** User shall be able to add hers and other users' progressions into her favorites.
  * **1.1.4.5.** User shall be able add exercises from her exercises to her progressions. 
  * **1.1.4.6.** User shall be able to change a progression to be public or private. 
  * **1.1.4.7.** User shall be able to search progressions. 
* #### 1.1.5. Exercise
  * **1.1.5.1.** User shall be able to create/edit/delete her exercises.
  * **1.1.5.2.** User must provide name, weight type to her exercises.
  * **1.1.5.3.** User shall be able to provide image, YouTube link, difficulty for her exercises.
  * **1.1.5.4.** User shall be able to add hers and other users' exercises into her favorites.
  * **1.1.5.5.** User shall be able to change an exercise to be public or private. 
  * **1.1.5.6.** User shall be able to search exercises. 
* #### 1.1.6. Training
  * **1.1.6.1.** User shall be able to select a workout to start training.
  * **1.1.6.2.** User shall be able to adjust rest time between sets/reps, enable/disable training sound, buzz and notifications before or during the training.
  * **1.1.6.3.** User shall be able to track exercises throughout the training. 
  * **1.1.6.4.** User shall be able to traverse previous/next exercises.
  * **1.1.6.5.** User shall be able to track sets of the ongoing exercise.
  * **1.1.6.6.** User shall be able skip or add additional rest time. 
  * **1.1.6.7.** User shall be able to see total elapsed time during the training. 
  * **1.1.6.8.** User shall be able to pause/resume the training.
  * **1.1.6.9.** User shall be able to stop the training with discard and save option.
  * **1.1.6.10.** User shall be able to change a training history to be public or private. 
  * **1.1.6.11.** User shall be able to re-execute a training in her training history, with the same settings and configurations.
### 1.2. System Requirements
  * #### 1.2.1. Popularity
    * **1.2.1.1.** System should count number of uses of a workout as a training.