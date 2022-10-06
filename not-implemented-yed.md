# Server functions not implemented yet

- cmd_notify = 1,
- cmd_status = 2,
- cmd_quit = 3,

- cmd_d_freeAll = 8,
- cmd_n_trace = 10,
- cmd_n_run = 12,
- cmd_n_cmd = 13,
- cmd_n_map = 14,
- cmd_n_setn = 16,
- cmd_n_fill = 17,
- cmd_n_before = 18,
- cmd_n_after = 19,


- cmd_g_head = 22,
- cmd_g_tail = 23,
- cmd_g_freeAll = 24,

- cmd_c_set = 25,
- cmd_c_setn = 26,
- cmd_c_fill = 27,

-  cmd_b_alloc = 28,
-  cmd_b_read = 30,
-  cmd_b_write = 31,
-  cmd_b_close = 33,
-   cmd_b_zero = 34,
-    cmd_b_set = 35,
-    cmd_b_setn = 36,
-    cmd_b_fill = 37,
-    cmd_b_gen = 38,

-    cmd_dumpOSC = 39,

-    cmd_c_get = 40,
-    cmd_c_getn = 41,
-    cmd_b_get = 42,
-    cmd_b_getn = 43,

-    cmd_s_getn = 45,

-    cmd_n_query = 46,

-    cmd_n_mapn = 48,

-    cmd_g_deepFree = 50,
-    cmd_clearSched = 51,

-    cmd_sync = 52,



-    cmd_b_allocReadChannel = 54,
-    cmd_b_readChannel = 55,

-    cmd_g_dumpTree = 56,
-    cmd_g_queryTree = 57,


-    cmd_error = 58,

-    cmd_s_newargs = 59,

 -   cmd_n_mapa = 60,
 -   cmd_n_mapan = 61,
 -   cmd_n_order = 62,

 -   cmd_p_new = 63,

# Some random ideas

use this notation to create synthdef binary


```erlang
	synthdef:new("playbuf", #{freq=400},
		     fun(
		       #{ugens:=
			 #{
			   'SinOsc':=SinOsc
			  },
			 ops:=
			 #{
			   'Sum':=Sum
			  }
			})->
				     A = SinOsc(freq,0.5,01),
				     B = SinOSc(freq2, 0,0),

				     C = Sum([A,B])
				     Out(0, C)
		     end
		    ).
```
