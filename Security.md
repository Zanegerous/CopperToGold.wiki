There is now account security:

Admin
User

And limited calls per user. Users can only make 20 calls per day of each image/text and scan text.
Admins are excluded from this limit and can do however many they want a day.

On account creation the user is populates with the basic data.


`

// Sets up basic user info on account creation
export const userSetup = async (user: any, userLevel: string) => {
  const database = getDatabase();
  const userUID = user.uid;
  const saveRef = `users/${userUID}/Account/`
  const itemRef = dbRef(database, saveRef);
  try {
    await set(itemRef, {
      securityLevel: userLevel,
      allowedQuery: 20,
      allowedTextSearch: 20
    });
  } catch (error: any) {
    console.error("Account Setup Error: ", error);
  }
}

`