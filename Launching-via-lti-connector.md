LTI connector is a useful tool (https://ltilib.uqcloud.net/connector/) when testing Think.Chat.Learn. With the LTI Connector tool, LTI launch requests can be mocked, provided the correct credentials are used.

 

For Think.Chat.Learn, the following configuration is required:

### For production:

* URL: [uthink.uqcloud.net/lti.php](http://uthink.uqcloud.net/lti.php)

* Secret key: <On Lastpass>

* oauth_consumer_key: [moocchat.uqcloud.net](http://moocchat.uqcloud.net/)

* roles: instructor / student

* context_id: <blackboard context id of the course e.g. CHEM1100S_6960_63638 would be 6960_63638>

* context_label: <Blackboard course ID e.g CHEM1100S_6960_63638>

* context_title: <Blackboard course Title e.g [CHEM1100] Chemistry 1 (St Lucia). Semester 2, 2019>

* lis_course_offering_sourcedid: Same as the context_id

* lis_course_section_sourcedid: Same as the context_id

 

### For development:

* URL: [http://localhost:<PORT>/user/login](http://localhost:8080/user/login)

* Secret key: does not matter, testMode should be set to true in server/config/Conf.ts

* oauth_consumer_key: [moocchat.uqcloud.net](http://moocchat.uqcloud.net/)

* custom_quizid: <quiz id that you want to launch>

* roles: instructor / student

* context_id: <blackboard context id of the course e.g. CHEM1100S_6960_63638 would be 6960_63638>