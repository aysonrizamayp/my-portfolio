<script setup>

	// Import the Notyf library for displaying notifications.
	import { Notyf } from 'notyf';

	// Import the default Notyf styles.
	import 'notyf/notyf.min.css';

	// Import ref() from Vue to create reactive state variables.
	import { ref, onMounted, onBeforeMount } from "vue";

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

		// Check if a reCAPTCHA token exists
        // recaptchaToken.value - stores the verification token returned by Google reCAPTCHA
		if(!recaptchaToken.value) {
		    // Display an error message if the user has not completed the reCAPTCHA challenge
		    notyf.error('Please verify that you are not a robot.');
		    // Stop the form submission process
		    return;
		}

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
    	} finally {
            // Reset the reCAPTCHA widget after the submission process completes, whether the request succeeds or fails.
            resetRecaptcha();
        }
	}

	/*reCAPTCHA Integration*/

    const SITE_KEY = '6LddmgQtAAAAAEcgtM5ZUeTAqbnKOwF6tBWJVd-L';  // Replace with your site key

    // The location where the reCAPTCHA checkbox will appear
    const recaptchaContainer = ref(null);
    // The ID of the reCAPTCHA widget after it is created
    const recaptchaWidgetId = ref(null);
    // Stores the token generated when the user completes reCAPTCHA
    const recaptchaToken = ref('');

    // Runs when the user successfully completes the reCAPTCHA challenge
    function onRecaptchaSuccess(token) {
        // Save the generated token
        recaptchaToken.value = token;
    }

    // Runs when the reCAPTCHA verification expires
    function onRecaptchaExpired() {
        // Remove the expired token
        recaptchaToken.value = '';
    }

    // Creates and displays the reCAPTCHA widget
    function renderRecaptcha() {

        // Check if the Google reCAPTCHA script is available
        if (!window.grecaptcha) {
            // Display an error if reCAPTCHA failed to load
            console.error('reCAPTCHA not loaded');
            // Stop the function
            return;
        }

        // Create the reCAPTCHA widget and save its ID
            // window refers to the browser window object
            // render() generates the reCAPTCHA checkbox inside recaptchaContainer.value
        recaptchaWidgetId.value = window.grecaptcha.render(recaptchaContainer.value, {
            // Your Google reCAPTCHA Site Key
            sitekey: SITE_KEY,
            // Displays the standard reCAPTCHA checkbox, making it easier for users to see and interact with on most forms.
            // Other value: 'compact' for a smaller widget
            size: 'normal',
            // Run this function when the user completes the reCAPTCHA challenge
            callback: onRecaptchaSuccess,
            // Run this function when the reCAPTCHA token expires
            'expired-callback': onRecaptchaExpired,
        });
    }

    // Function that resets the reCAPTCHA widget
    function resetRecaptcha() {
        // Check if the reCAPTCHA widget has already been created
        if (recaptchaWidgetId.value !== null) {
        // Reset the widget to its initial state
        window.grecaptcha.reset(recaptchaWidgetId.value);
        // Clear the stored verification token
        recaptchaToken.value = '';
        }
    }  

    // Run this code after the component is mounted to the page
    onMounted(() => {
        // Check if the Google reCAPTCHA library has finished loading
        const interval = setInterval(() => {
            // Verify that the grecaptcha object and render() method are available
            if (window.grecaptcha && window.grecaptcha.render) {
                // Create and display the reCAPTCHA widget
                renderRecaptcha();
                // Stop checking once the widget has been rendered
                clearInterval(interval);
            }
            // Check every 100 milliseconds if the Google reCAPTCHA library has loaded
        }, 100);

        // Run cleanup code before the component is removed
        onBeforeUnmount(() => {
            // Stop the interval to prevent unnecessary checks
            clearInterval(interval);
        });
    });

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

	                <!-- The location where the reCAPTCHA checkbox will appear -->
                    <div class="d-flex justify-content-end mt-2">
                        <div ref="recaptchaContainer"></div>
                    </div>
	            </form>
	            
	        </div>
	    </div>
	</div>
	<!-- End of Contact -->
</template>

<style scoped>
	
</style>
