### Globals
Accessed by doing: `game.globals`

Variables:
<pre><code>float realtime;
int framecount;
float absolute_frametime;
float curtime;
float frametime;
int max_clients;
int tickcount;
float tick_interval;
</code></pre>
### Engine
Accessed by doing: `game.engine`

Functions:
<pre><code>int get_local_player();
void execute_client_cmd();
void get_view_angles(angle& va);
</code></pre>