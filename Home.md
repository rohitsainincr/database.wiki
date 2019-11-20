
istar_user
introduction
This table stores basic details of all the users in the system. Every user of saleken has an entry in the istar_user table. The fields in this table are:
•	Id: The primary key(unique id) of the istar_user table and cannot be null
•	Email: The email address of the user, cannot be null
•	Password: The md5 hash of the password for the user
•	Created_at: Timestamp of the date on which user was created
•	Mobile: The mobile number of the user. This mobile number is also used as the default caller id when the user places calls from the system
•	Auth_token: token id is used to get user information like user’s email, name
•	Login_type: it is used to login type like login by google, Facebook.
•	is_verified: it is used to user verified or not and have two value true-> t, false->f.
•	is_supend----------------------??
•	is_supended: it is used to user suspended or not and have two value true-> t, false->f.
•	is_deleted: user is deleted or not if user is deleted than value t(true) and not deleted f(false).
•	show_real_time_notification----------???
•	fcm_token: this id is used for Android 
•	Designation: it is defined user designation (role)such as Sale Associate, Sale Manager, IT Admin.


welcome_message (Anurag---??)
 introduction
  this table stores basic details of display message. The fields in this table are:
•	id: it is unique id of welcome_meassage table and can not be null.
•	message: -------????
•	organization_id: this id is mapped from organization table.
•	title:---??
•	type:----???




user_role
introduction
this table have stores basic details of user and user’s role.   it is mapped from user to role. There are fields in this table:
•	userid: this id is mapped from istar_user table and can not be null.
•	roleid: this id is mapped from role table and can not be null.





User_Profile
Introduction 
This table stores basic details of all the users in the system. Every user of saleken has an entry in the user_profile table. The fields in this table are: 
•	address_id: this id is mapped from address table.
•	name: it is defined all user’s name of salesken.
•	dob : it is defined date of birth of all user of salesken.
•	gender: it is defined gender of user who is male or female.
•	profile_image: it have URL(link) of image.
•	user_id: it is mapped from istar_user table .
•	aadhar_no: it have addhar no of user of salesken
•	father_name: it have father name of user.
•	mother_name: it have mother name of user.
•	user_category: it have category of user. 
•	religion: it is defined of religion of user.
•	caste_category:-----??
•	place_of_birth: it is define place of date of birthday of user.
•	twilio_number: it is define twilio number
•	sip_username: it is defined of user name of sip
•	sip_password: it is defined password of sip.
•	sip_url:             it is defined of url of sip.


user_manager
Introduction
This table store basic details of user and manager.  It is mapped from user to manager. There are fields in this table.
•	user_id: this id is mapped from istar_user tables.
•	manager_id: this id is mapped from istar_user table.



user_login_log.
Introduction
This table have basic details of user login.  it is mapped from istar_user table. there are some fields in
this table:
•	user_id : this id is mapped from istar_user table and can not be null.
•	created_at: it timestamp of user on which user was login
•	action: -------??
•	Id: it is unique id of user login 
•	City: it is defined city of user login.

Task
Introduction:
This table have some basic details of Task. It is defined of complete, incomplete task and follow up task,
and schedule task of user. There are fields in this table:
•	id: it is unique id of task and can not be null.
•	name: it is define the name of task and can not be null.
•	description: it is defined description of task.
•	priority: -------???
•	owner: this id is mapped from user_manager table.
•	actor: this id is mapped from istar_user.
•	status: it is defined status of task which may be completed or incomplete
•	start_date: it is timestamp of started date of task.
•	end_date: it is timestamp of ended of date of task.
•	duration_in_hours: ---??? 
•	assignee_group: ---?
•	assignee_member: ----?
•	is_repeatative: ---?
•	followup_date: it is timestamp of follow up task 
•	is_active: it is defined status of task.
•	tags: ----??
•	created_at: it is timestamp of date on which task was created.
•	updated_at: it is timestamp of date on which task was updated.
•	is_timed_task: ---??
•	follow_up_duration_in_days:  it is day of schedule when task will be do.
•	task_type: it is defined of type of task suck as call, webinar, email
•	lead_id: it is id which is mapped from lead table.
•	call_duration: it is time duration in hour of task which is difference of start date and end date.
•	score: -----?? 
•	latitude: ----??
•	longitude: ----??
•	analytics: ----??
•	call_rating: it is defined call rating of call.
•	sales_contact_id: this id is mapped from sales_contact_person tables.
•	pipeline_id: this id is mapped from pipeline table.
•	stage_id: this id is mapped from stage_task table.
•	voice_quality------------?
•	talk_ratio: it is defined of ratio of talk(calling).
•	Sentimen: ----????
•	special_score: -------??
•	disposition: it is define disposition of task such as (NotDisposed, NoResponse, CallAnswered, Dropped, VoiceMail, WrongNumber).
•	callsid: -----??
•	direction: -----???
•	cost: ------???
•	agent_amplitude:----???
•	customer_amplitude: -----??
•	audio_url: it is url (link) of audio of task.

              





  

















             

