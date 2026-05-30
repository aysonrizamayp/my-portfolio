<script setup>

	// Import the Notyf library for displaying notifications.
	import { Notyf } from 'notyf';

	// Import the default Notyf styles.
	import 'notyf/notyf.min.css';

	// Import ref() from Vue to create reactive state variables.
	import { ref } from "vue";

	// Create a new Notyf instance for displaying success and error notifications.
	const notyf = new Notyf();

	// Reactive variable for storing the user's name, email and message input.
	const name = ref("")
	const email = ref("")
	const message = ref("")
	// Reactive variable used to track the loading state during form submission.
	const isLoading = ref(false);

	// Web3Forms Access Key used to authenticate form submissions.
	const WEB3FORMS_ACCESS_KEY = "b62dcd0d-2c55-4b1d-a834-f5f5213f3fae";

	// Email subject that will appear when a form submission is received.
	const subject = "New message from Portfolio Contact Form";

	// The submitForm() function handles the contact form submission.
	// It sends the form data to Web3Forms and displays a notification based on the result.
	const submitForm = async () => {

	    // Set the loading state to true while the form is being submitted.
	    isLoading.value = true;

	    try {
	        // Send a POST request to the Web3Forms API endpoint.
	        // fetch() API is a built-in JavaScript function used to send HTTP requests to a server.
	        const response = await fetch("https://api.web3forms.com/submit", {
	            method: "POST",

	            // Specify that the request body contains JSON data.
	            headers: {
	                "Content-Type": "application/json",
	                Accept: "application/json",
	            },

	            // Convert the form data into a JSON string and include the access key.
	            body: JSON.stringify({
	                access_key: WEB3FORMS_ACCESS_KEY,
	                subject: subject,
	                name: name.value,
	                email: email.value,
	                message: message.value,
	            }),
	        });

	        // Convert the API response into a JavaScript object.
	        const result = await response.json();

	        // Check if the form submission was successful.
	        if (result.success) {

	            // Log the response to the browser console.
	            console.log(result);

	            // Reset the loading state.
	            isLoading.value = false;

	            // Display a success notification.
	            notyf.success("Message Sent!");
	        }

	    } catch (error) {

	        // Log any errors that occur during form submission.
	        console.log(error);

	        // Reset the loading state.
	        isLoading.value = false;

	        // Display an error notification.
	        notyf.error("Failed to send message.");
    	}
	}
</script>

<template>
	<!-- Start of Contact -->
	<h1 class="text-center my-4 pt-5" id="contact">Contact</h1>
	<div class="contact-section">
	    <div class="row align-items-center mt-4">
	        <div class="col-md-6 map-container">
	            <iframe id="gmap_canvas" src="https://maps.google.com/maps?q=centro%20escolar%20university%20manila&t=&z=13&ie=UTF8&iwloc=&output=embed" frameborder="0" scrolling="no" marginheight="0" marginwidth="0"></iframe>
	        </div>
	        <div class="col-md-6">
	        	<!-- Bind the submitForm() function to the form submit event. -->
	        	<!-- The .prevent modifier prevents the default form behavior and page refresh. -->
	            <form @submit.prevent="submitForm">

	                <div class="mb-3">
	                	<!--  v-model="name" -->
	          			<!-- Bind the input field to the name reactive variable using v-model. -->
						<!-- Any value entered in this field is automatically stored in the name state. -->
	                    <input type="text" v-model="name" class="form-control contact-form-control" placeholder="First Name M.I. Last Name">
	                </div>
	                <div class="mb-3">
	                    <input type="email" v-model="email" class="form-control contact-form-control" placeholder="Email">
	                </div>
	                <div class="mb-3">
	                    <textarea class="form-control  contact-form-control" v-model="message" rows="6" placeholder="Message"></textarea>
	                </div>

	                <div class="form-footer">
	                    <div class="social-icons">
	                        <a href="https://www.linkedin.com/in/charles-babbage-8291a6211/" id="linkedin"><i class="fab fa-linkedin"></i></a>
	                        <a href="https://gitlab.com/cbabbage0991" id="gitlab"><i class="fab fa-gitlab"></i></a>
	                        <a href="https://github.com/cbabbage0991" id="github"><i class="fab fa-github"></i></a>
	                    </div>

	                    <!-- Bind the disabled attribute to the isLoading state. -->
						<!-- Display "Sending..." when isLoading is true, otherwise display "Submit". -->
	                    <button type="submit" class="submit-btn pl-5 pr-5" :disabled="isLoading">{{isLoading ? "Sending..." : "Submit"}}</button>
	                </div>
	            </form>
	            
	        </div>
	    </div>
	</div>
	<!-- End of Contact -->
</template>

<style scoped>
	
</style>
