Accessed by doing: `game.callbacks`

Functions:

<pre><code>void add_callback(const char* callback, lua_fn function) // registers a callback in a certain hook
void enable_all_callbacks() // enables all registered callbacks
void disable_all_except(const char* callback) // disables all callbacks except for the one passed in
</code></pre>