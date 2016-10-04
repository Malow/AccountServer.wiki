Take failedLoginAttempts into use. If more than 10 then send OTP to email, this is now needed combined with the password to login via a special with-OTP-login request. Normal login request just starts responding result false with error text OTP-login required when this is done. Make OTP valid for 24 hours, while it hasn't expired don't send new OTPs, when it expires send a new when a normal login attempt is made. Maybe this OTP and the DateTime doesn't need to be persisted, in-memory is fine probably. 

Make PW-reset token valid for only 24 hours. Maybe this token and the DateTime doesn't need to be persisted, in-memory is fine probably. 

Add multithreaded request-handling. Use NamedMutex, however the memory usage might be a concern, measure it and think about making it possible to reset it.

Measure memory usage and make in-memory caching configureable. It might consume a lot of memory to do it the current way where every active account is cached in-memory. Maybe add a job to clear the in-memory cache every X hours/days.