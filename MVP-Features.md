----- Table: Users -----

         • Users can use a demo login to try the site.
         • Users can't use certain features without logging in (like posting and commenting).
         • Logged in users are directed to their home feed where posts made by other users are shown.
         • Logged out users are directed to a splash page asking them to login again.


----- Table: Posts -----

    GET

        • Landing page shows off all the posts, with the most recent being first
        • Clicking on a post sends you to the posts details, with comments underneath
        • For logged in users, can see all their posts via a button in a dropdown

    POST

        • New posts can be made by logged in users in the navbar
        • After submitting, sends you to the post details

    PATCH

        • Logged in users can click on a post in their manage posts page to make edits

    DELETE

        • Logged in users can click on a post in their manage posts page to delete said post.

----- Table: Comments -----

    GET

        • Anyone can see comments on a post via the post details page


    POST

        • New comments can be made by logged in users in the navbar
        • After submitting, sends you to the post details, with your comment showing up at the top of all the comments

    PATCH

        • Logged in users can click on their comment in their manage comments page to make edits or just do it on the post details page the comment is on

    DELETE

        • Logged in users can click on their comment in their manage comments page to delete or just do it on the post details page the comment is on

## Future Features

----- Table: Favorites -----

    GET

        • Logged in users can see their favorite'd posts on their profile page


    POST

        • Logged in users can click on a heart on either the post card of landing page or the post details page to add the post to their favorites

    PATCH

        • 

    DELETE

        • Logged in users can remove favorites from their favorites page on the profile page with a remove button

----- Table: User Albums -----

    GET

        • Users can see their albums on their favorite's page


    POST

        • Users can click on a folder button to make a new album
        • Then, for posts they favorite, they can put them into any of the folders they've made

    PATCH

        • 

    DELETE

        • Logged in users can delete their albums via a button on the favorite's album page