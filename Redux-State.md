This site takes advantage of Redux for managing state. The current shape of the state is represented below:

##  Overall view of state
{avatar, dailies, habits, session, todos} 

![Screenshot 2022-12-15 at 2 00 26 PM](https://user-images.githubusercontent.com/108880502/207945159-f6575986-3d78-4811-bd75-d124cf0bdb56.png)


## A Sample of Each Slice of State

### Avatar
avatar: 
    accent,
    animal_ears,
    animal_tails,
    background,
    bangs,
    body,
    facial,
    glasses,
    headband,
    id,
    skin,
    style,
    userId,
    wheelchair,
  

### Dailies
dailies: 
      id,
      difficulty,
      display_order,
      due,
      id,
      notes,
      repeats,
      repeats_on,
      start_date,
      streak,
      title,
      userId,
    

### Habits
habits: 
      id, 
      difficulty,
      display_order,
      id,
      negative_counter,
      negative_habit,
      notes,
      positive_counter,
      positive_habit,
      reset_counter,
      strong_habit,
      title,
      userId
    

session: 
    user: 
      created_at,
      email,
      experience,
      gold,
      health,
      id,
      level,
      login_date,
      username
  
todos: 
      id, 
      completed,
      difficulty,
      display_order,
      due_date,
      id,
      notes,
      title,
      userId
  


