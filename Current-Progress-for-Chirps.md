
### Chirps Part 2

1. Login & Register Elements are still inconsistent

     Need clarification on this. Incomplete


2. Add a "profile_img_url" column to the Users table and model. This should be a string.

     This is implemented as "profile_image_url" where every user is given a default profile picture url. It is added to "$fillable" in the User model and migration as a string value.


3. Show the profile image instead of the text bubble next to the chirper's username.

     The text bubble svg was swapped with the profile image that is passed into the view in an img src attribute "{{ $user->profile_image_url }}".


### Chirps Part 3

1. Request an AWS instance and a DNS assignment for chirp.dkc-series.com.

     Incomplete


2. Clone repo to new server, set up apache to serve the project to requests for your new dns assignment.

     Incomplete


3. Request SSL certs on this server.

     Incomplete


### Chirps Part 4

1. Make the profile image larger in the chirp feed.

     The profile image has dimensions of 50 x 50px, large enough for viewing. This could be made larger.


2. Add a new tab 'All Chirpers' that shows all of the users, with their images, names, when their account was created, and a count of their posts.

     This route was implemented as: 

	```Route::get('chirps/all', [ChirpController::class, 'all'])->name('chirps.all');```

     The corresponding "all" method in the ChirpController is:

	$users = User::latest()->get();
	return view('chirps.all', ['users' => $users]);

     Using this I passed all the user attributes to the view in a @foreach, minus the chirp count functionality.

     For incrementing and decrementing the total number of chirps for post and deletion I first added a new column, an integer "chirp_count" to the Users table. This is to track the current total chirps for a given user.

     Then logic was added to the store method in the ChirpController:

    	$userid = Auth::user()->id;
    	$users = User::find($userid);
    	$users->increment('chirp_count', 1 );

     When a user submits a chirp, I get the ID of the currently logged in user and find the user in the Users table. I then increment the chirp count by a value of 1.

     On the delete method for the ChirpController, I do the same thing but decrement:

        $users->decrement('chirp_count', 1 );


3. Refactor the image update method in the controller to be part of the create/update method. It should not be a separate form

     Need clarification on this. Still need to implement a way to upload custom profile images.
Incomplete


     (This wasn't part of the instructions)


   3.5. (Made a route and profile page for the logged-in user which shows all of their chirps.)

     A new route was included for the profile page:

	Route::get('chirps/profile', [ChirpController::class, 'profile'])->name('chirps.profile');

     The logic for the profile view method is:

        $userId = Auth::user()->id;
        $chirps = Chirp::latest()->where('user_id', '=', $userId)->get();
        return view('chirps.profile', ['chirps' => $chirps]);

     This gets the logged in user's ID and gets the chirps, only their chirps sorted by latest, to get passed to the view.

     In a @foreach, all the chirps get passed into view, "My Profile Page", in an identical fashion to the "Recent Chirps" page.

     (This wasn't part of the instructions)


4. Get a route and profile page for a user which shows all of their chirps.

     To create user profile pages, I established a new route:

	Route::get('chirps/user/{id}', [ChirpController::class, 'user'])->name('chirps.user');

     A new method "user" for the ChirpController includes this logic:

        $userAttrs = User::where('name', '=', $name)->get()->first()->id;
        $chirps = Chirp::latest()->where('user_id', '=', $userAttrs)->get();
        $userAccs = User::where('name', '=', $name)->latest()->get()->first();
        return view('chirps.user', ['chirps' => $chirps], ['users' => $userAccs]);


     I get the ID for the User through their name, which gets clicked on through the view page. From that, I grab all the chirps for said user to pass into the view. In a @foreach, the user's chirps are retrieved.


5. When clicking on a user's image or username, and when clicking on the user in the "All Chirpers" tab, show their profile page.

     I used "/chirps/user/{{$user->name}}" as the href attribute for the anchor tags for the profile image and names for the chirps, recent chirps, and all chirpers pages. These links are "included" when the elements are loaded in the view.


6. Add a block above the chirps on a users profile, which has their username, profile pic, when their account was created and a count of their chirps.

     The logic from the all method was copypasted for the topmost profile section, where all of the user attributes were pulled, not just the ID. This could definitely be shortened. The user attributes are brought in through blade templates.


7. Add new model and migration for 'comments', with belongsTo relations to chirps and users. add hasMany relations to chirps and users models.

     The "Comment" model was created, adding a belongsTo relation to chirps and users:

    	public function chirp(): BelongsTo {return $this->belongsTo(Chirp::class);}
    	public function user(): BelongsTo {return $this->belongsTo(User::class);}

     My migrations look like this:

        $table->id();
        $table->foreignId('chirp_id')->constrained()->cascadeOnDelete();
        $table->foreignId('user_id')->constrained()->cascadeOnDelete();
        $table->string('content')->nullable();
        $table->timestamps();

     I associate the comments with 'chirp_id' and 'user_id' corresponding to the IDs in the Chirps and User tables, respectively. A column for the comment content is added.

     On the Chirp and User models:

   public function comment(): HasMany{return $this->hasMany(Comment::class);}


8. Add a Comments controller.

     The controller "CommentController" was added.


9. Add routes and methods for create, update, and destroy comments. Stub them for now.

     These routes were added:

	Route::get('chirps/{chirp}/comments', [CommentController::class, 'index'])->name('chirps.comments.index');
	Route::post('chirps/{chirp}/comments', [CommentController::class, 'store'])->name('chirps.comments.store');
	Route::delete('/comments/{comment}', [CommentController::class, 'destroy'])->name('comments.destroy');


10. Modify the chirps controller so that it fetches chirps with comments and hands them to the view. Do not change the view yet.

     My approach was putting logic in the store method for creating comments and redirecting the view to the index page.

        Comment::create([
             'user_id' => Auth::user()->id,
             'chirp_id' => $chirp->id,
             'content' => request()->get('content')
        ]);

        return redirect(route('chirps.index'));

     I grab the logged-in user's ID, the ID of the chirp being commented on, and the comment contents and pass them to the database.


11. Modify your views to display the comments under the chirps.

     On the chirps page I include a @foreach for "$chirp->comment as $comment" to list every comment for a given chirp in chronological order. I currently include the content of the comment prepended with the user ID. This should ideally include the user's name from the User's table instead.


12. Add an input box below the latest comment to allow users to add comments. it should be a form that submits to the addComment route. Leave the route stubbed for now.

     On the chirps page I included a form with a textarea that does a POST request to submit the input to the 'content' for the chirps.comments.store route. Like in step 10 I get the content as well as getting the user and chirps IDs and submitting that to the Comment table.


13. Add a delete comment button that is only visible if the current user owns the comment, it should submit to the destroy comment route. Leave the route stubbed for now.

     Under every comment on the chirps page, the following is included:

        @if ($chirp->user->is(auth()->user()))
            <form method="POST" action="{{ route('comments.destroy', $comment) }}">
	    @csrf
            @method('delete')
	    ...
	@endif

     This checks if the chirp's user (the one who created said chirp) is the same as the logged in user. Only if that checks out will the Delete option be available. At least that's the intent.








