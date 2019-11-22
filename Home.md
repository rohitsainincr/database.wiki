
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
•	is_supend----------------------??not used
•	is_supended: it is used to user suspended or not and have two value true-> t, false->f.
•	is_deleted: user is deleted or not if user is deleted than value t(true) and not deleted f(false).
•	show_real_time_notification.  It is used to show notification of task.
•	fcm_token: this id is used for Android 
•	Designation: it is defined user designation (role)such as Sale Associate, Sale Manager, IT Admin.


welcome_message
 introduction
  this table stores basic details of display message. The fields in this table are:
•	id: it is unique id of welcome_meassage table and can not be null.
•	message: it is defined text message which is display after doing task.
•	organization_id: this id is mapped from organization table.
•	title: it is 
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
•	caste_category:-----??not used
•	place_of_birth: it is defined place of date of birthday of user.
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
•	action: it is defined status of user login.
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
•	is_repeatative: it is defined that task is repeatative or not.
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

              




stage_task
Introduction
This table stores basic details of stage task table. It is define stage of task.  There are some fields AS:
•	id: it is unique id of stage_task.
•	task_name: it is name of stage task.
•	task_type: it is defined of type of task.
•	description: it is defined some description of Task.
•	created_at: it is timestamp of date on which stage of task was created.
•	updated_at: it is timestamp of date on which stage of task was updated.
•	stage_id: this id is mapped from pipeline_stage table.
•	deleted: it is defined stage_task is deleted or not which have two value t(true) and f(false).

task_comment
Introduction
This table store basic details of task comment table. It is defined of comment of task such as bad and good. There are some fields As:
•	Id: it is unique id of task comment which can not be null.
•	task_id: this id is mapped from task table.
•	user_id: this id is mapped from istar_user.
•	comment: it is defined comment of task.
•	created_at: it is timestamp of date on which comment of task.
•	updated_at: it is timestamp of date on which last comment of task.
•	comment_type:  it is defined of comment type of task.
•	snippet_id: it is mapped from snippet table.
•	snippet_time: it is defined time of snippet.
        
           
sales_manager_profile
Introduction
This table store basic details of sale manager profile. it is defined information of sale manager.
•	id:  it is unique id of sale manager which can not be null.
•	timezone: it is mapped from current local time.
•	location: it is location of sales manager. 
•	language: ----??not used
•	currency: it is defined currency of sales.
•	user_id: it is mapped from istar_user table.
•	language_pref: it is defined language of sales manager
•	check_point_questions: -----???


role
Introduction: 
It is stores some basic details. it is defined role of user such as sale associate and sale manager and it admin. There are some fields of as:
•	id:  it is unique id of role which can not be null. 
•	role_name: it is name of role of user.
•	created_at: it is timestamp of date on which was assigned roled.






Product
Introduction:
It is stores some basic details and it is defined some information of product. There are some fields as:
•	id: it is unique id of product which can not be null.
•	name:  it is defined name of product.
•	organization_id: this id is mapped from organization table.
•	created_at: it is timestamp of date on which product was created.
•	updated_at: it is timestamp of date on which product last was updated.
•	signal_color: it is defined color of product.
•	description: it is defined description of product.
•	image: it is defined url (link) of product.
•	deleted: it is timestamp of date o which product was deleted.
•	price: it is defined price of product.



product_asset
Introduction:
It is store the basic details of about document.  It is defined documentation of product. There are some filed as:
•	Id:  it is unique id of product_asset table which can not be null.
•	product_id: this id is mapped from product table.
•	asset_type: it is defined type of documentation of product such as pdf, doc, ping.
•	asset_url: it is url (link) of documentation of product.
•	asset_value: it is defined the value of documentation of product.
•	asset_name: it is name of documentation of product.
•	created_at: it is timestamp of date when documentation was assigned in product.
•	updated_at: it is timestamp of date when last documentation was updated.
•	is_active: it is defined status of documentation is active or not.







product_signal
Introduction:
It is store basic details of product_signal table.  It is defined about signal of product. There are some fields as:
•	id: it is unique id of product signal table which can not be null.
•	name: it is defined name of product signal.
•	color: it is defined color of product signal. 
•	value: it is defined value of product signal. 
•	product_id: this id is mapped from product table.
•	created_at: it is timestamp of date on which signal of product was created.
•	updated_at: it is timestamp of date on which signal of product was las updated.
•	is_active: it is defined that signal is active or not.
•	type: it is defined type of signal of product.
•	engine:---??
•	match_type:---??
•	do_generate:------??

pipeline_team
Introduction:
It is store some basic details of pipeline and team. It is mapped from pipeline and team. There are some fields as:
•	pipeline_id: this id is mapped from pipeline table.
•	team_id: this id is mapped from istar_group table.
         



pipeline_stage
¬¬¬¬Introduction:
It is store basic details of pipeline stage. Thera are some fields as:
•	id: it is unique id of pipeline stage table and can not be null.   
•	stage_name: it is defined name of stage.
•	created_at: it is timestamp of date on which stage of pipeline was created.
•	updated_at: it is timestamp of date on which stage of pipeline was created.
•	pipeline_id: this id is mapped from pipeline table.
•	deleted: it is defined stage of pipeline is deleted or not.



pipeline_product
Introduction:
It is store some basic details of pipeline and product. It is mapped from pipeline and product. There are some fields as:
•	pipeline_id: this id is mapped from pipeline table.
•	product_id: this id is mapped from product table.
         


sales_contact_person
Introduction:
It is store some basic details of sales_contact_person. It is defined information of sale. There are some fields as:
•	id: it is unique id of sales contact person which can not be null.
•	name: it is defined name of sale contact person.
•	email: it is defined email of sale contact person.
•	phone_number: it is defined phone no of sales contact person.
•	lead_id: this id is mapped from lead table.
•	office_phone_number: it is defined office phone number.
•	company_name: it is defined company_name of sale contact person.
•	city: it is defined city name of sale contact person.
•	state: it is defined state of sale contact person.
•	created_at: it is timestamp of date when sale contact person was created. 
•	updated_at: it is timestamp of date when sale contact person was last updated.
•	language_pref: it is defined language of sale contact person.
•	country: it is defined country of sale contact person.
•	job_title: it is defined job title of sale contact person.




snippet
Introduction
 It is store some basic details of snippet table.  There are some fields as:
•	id: it is unique id of snippet.
•	from_time: it is at stared time in second when customer/agent will be do start speak for each snippet.
•	to_time: it is at ended time in second when customer/agent will be stop for each snippet.
•	confidence: it is probability of match snippet.
•	text_: it is text of speaker.
•	Speaker: it is defined speaker who is customer/agent.
•	task_id: this id is match from task table.


signal_generated
Introduction: 
It is store basic details of signal generated table. There are some fields as:
•	id: it is unique id of signal generated table.
•	signal_id: this id is mapped from product_signal table.
•	text_: it is defined text of signal generated.
•	created_at
•	snippets_id: this id is mapped from snippet table.


signal_caught
Introduction:
 It is store basic details of signal caught. There are some fields as:
•	snippet_id: this id is mapped from snippet table.
•	signal_generated_id: this id is mapped from signal_generated table.
•	Score: -----??
•	match_method:  ------??




user_sip
Introduction:
It is store basic details of user sip table. There are some fields as:
•	id: it is unique id of user sip which can not be null.
•	user_id: this id is mapped from istar_user table.
•	sip_username: it is defined user name of sip.
•	sip_password: it is password of user name of sip.
•	sip_url: it is url (link) of sip.
•	provider : which company provide sip.
•	is_active: it is defined status of sip is active or not.

sales_ideal
Introduction
It is store basic details of sales ideal table.  And it defined that task is ideal or not. There are some fields as:
•	id: it is unique id of sale ideal 
•	task_id: this id is mapped from task table.
•	is_ideal: it is defined that task is ideal or not.
•	created_at: it is timestamp of date when ideal task was created.
•	updated_at: it is timestamp of date when  ideal task was last updated.
•	user_id: this id is mapped from istar_user table.






sales_favorite
Introduction
It is store basic details of sales favorite table.  And it defined that task is favorite or not. There are some fields as:
•	id: it is unique id of sale ideal 
•	task_id: this id is mapped from task table.
•	is_favorite: it is defined that task is favorite or not.
•	created_at: it is timestamp of date when favorite task was created.
•	updated_at: it is timestamp of date when favorite task was last updated.
•	user_id: this id is mapped from istar_user table.






sales_user_task_signal
Introduction: 
it is store basic details of sales user task signal table. And it is defined information about the signal.
There are some fields as;
•	id: it is unique id of sale user task signal which can not be null.
•	name: it is defined name of signal.
•	value: it is defined how many signal will be match.
•	user_id: this id is mapped from istar_user table.
•	task_id: this id is match from task table.
•	signal_id: this id is match from product_signal table.
•	created_at: it is timestamp of date on which signal was generated.
•	actor: this is name who will do task.

twilio_call_log
Introduction
It is store basic details of twilio call log table. And it is defined information about twilio calling. There
are some fields as:
•	id: it is unique id of twilio call log table.
•	sid: -----???
•	duration: it is defined time in second of calling.
•	country: it is defined country name.---??
•	task_id: this id is mapped from task table.
•	Price: it is defined price of call.
•	price_unit:  it is defined unit of price.
•	call_from: it is mobile no of agent.
•	call_to: it is mobile no of customer.
•	parent_call_sid: ----??
•	direction:---??
•	start_time: it is timestamp of start time of calling.
•	Status: it is status of task that is completed or incomplete.
•	asr:    ----??
•	nlu:----???



twilio_js_log
Introduction:
It is store basic details of twilio js log. And it is defined information about of twilio. There are some fields as:
•	Id: it is unique id of twilio js log table which can not be null.
•	sid: ----???
•	user_id: this id is mapped from istar_user table.
•	message: ---------??
•	created_at:  ---??



twilio_must_allow_numbers
Introduction:
It is store basic details of twilio must allow number.  And it is defined some information about twilio must allow number table. There are some fields as:
•	id: it is unique id of twilio must allow numbers table.
•	phone_number: it is mobile no.
•	is_active:----??
•	created_at:   -----??


Playbook
Introduction: 
It is store some basic details of playbook table. And it is defined that imaginary of sales. There are some fields as:
•	id: it is unique id of playbook which can not be null.
•	name: it is name of playbook.
•	created_at: it is timestamp of date on which playbook was created.


playbook_product
Introduction: 
it is store some basic details of playbook product table. And it is defined information about playbook and product.
•	product_id: this id is mapped from product table.
•	playbook_id: this id is mapped from playbook table.


playbook_stage
Introduction: 
it is store some basic details of playbook stage table. And it is defined information about playbook and task stage  table. There are some fields as:
•	id: it is unique id of playbook stage table which can not be null.
•	name: it is name of playbook stage table.
•	playbook_id: this id is mapped from playbook table.

playbook_stage_snippet
Introduction:
It is store some basic details of playbook stage snippet table. And it is defined some information about snippet table. There are some fields as:
•	snippet_id: this id is mapped from snippet table.
•	playbook_stage_id: this id is mapped from playbook_stage table.
•	id: it is unique id of playbook stage snippet table which can not be null.
•	text_: it is text message of snippet for every stage.









