Installation and set-up instructions can be found at https://www.npmjs.com/package/ember-ajax

Here is an example of a POST request
in the controller:
``` JavaScript
import Ember from 'ember';

export default Ember.Controller.extend({
	ajax: Ember.inject.service(),
	actions: {
		sendRequest(){ // function called from the button
			self = this;
			let ajaxPost = this.get('ajax').post('/api/client' , {
				type: 'application/json',
				data: {client: {
					name: 'Alice',
					location: "Wonderland
				}}, 
			}).then(function(data){
					// called on success
					// do stuff
					console.log("status is " + JSON.stringify(data));
					self.transitionToRoute('login'); //change route
				},
				function(data){
					// called on failure
					// do stuff
					console.log("status is " + JSON.stringify(data));
				});
			return ajaxPost;
		}
	}
});
```