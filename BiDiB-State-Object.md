# Handling of BiDiB Communication

The sending and receiving of BiDiB messages to and from the BiDiB boards are handled by two pthreads that are [forked](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_util.c#L61-L68) after serial communication has been established with the BiDiB boards:
* [`bidib_receiver_thread`](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_receive.c#L668): Periodically checks the serial communication for new messages that have been sent from the BiDiB boards. Message types are handled by [`bidib_handle_received_message(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_receive.c#L196).
* [`bidib_autoflush_thread`](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_send.c#L104): Periodically flushes the contents of the BiDiB message buffer out to the serial communication, which have been placed in by [`bidib_buffer_message_with_data(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_send.c#L192).

All message types are defined in [include/definitions/bidib_messages.h](https://github.com/uniba-swt/libbidib/blob/master/include/definitions/bidib_messages.h).


# State Object Updates

The [BiDiB state](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state.c#L48) is stored in a [`t_bidib_track_state_intern`](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state_intern.h#L47) data structure. It is sometimes updated after an actuate command is sent to the BiDiB boards, or after a BiDiB feedback message has been received, e.g.:
* [`bidib_send_cs_drive_intern(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/lowlevel/bidib_lowlevel_track.c#L58): After a drive command has been sent, [`bidib_state_cs_drive(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state_setter.c#L207) is called to update the train state.
* [`bidib_state_cs_accessory(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state_setter.c#L324): Called after the position of a point has been set.
* [`bidib_handle_received_message(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_receive.c#L196): When BiDiB feedback messages are being handled, the BiDiB state is updated accordingly. For example, when a change in track occupancy has been detected ([`MSG_BM_ADDRESS`](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_receive.c#L382)), [`bidib_state_bm_address(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state_setter.c#L589) is called to update the states of the track segments, which in turn calls [`bidib_state_update_train_available(void)`](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state.c#L597) to update the train positions. As another example, when feedback on a point change has been detected ([`MSG_ACCESSORY_STATE `](https://github.com/uniba-swt/libbidib/blob/master/src/transmission/bidib_transmission_receive.c#L428)), [`bidib_state_accessory_state(...)`](https://github.com/uniba-swt/libbidib/blob/master/src/state/bidib_state_setter.c#L52) is called to update the states of the points.


# Accessing the State Object

The state of specific track elements can be retrieved by calling one of the `bidib_get_..._state(...)` functions and providing the name of the track element (defined in the Yaml configuration files), e.g.:
* [`bidib_get_point_state(const char *point)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L713)
* [`bidib_get_signal_state(const char *signal)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L759)
* [`bidib_get_peripheral_state(const char *peripheral)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L803)
* [`bidib_get_segment_state(const char *segment)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L829)

These functions iterate over the state object until it finds the name of the provided track element. The index of the track element in the state object can be retrieved, so that its state can be accessed directly in constant time.

The entire BiDiB state is retrieved by calling [`bidib_get_state(void)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L169) from [src/highlevel/bidib_highlevel_getter.c](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L169), which returns a [`t_bidib_track_state`](https://github.com/uniba-swt/libbidib/blob/master/include/definitions/bidib_definitions_custom.h#L376) data structure. The index of a track element in the state object can be retrieved with one of the following functions:
* [`bidib_get_point_state_index(const char *point)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L677)
* [`bidib_get_signal_state_index(const char *signal)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L689)
* [`bidib_get_segment_state_index(const char *segment)`](https://github.com/uniba-swt/libbidib/blob/master/src/highlevel/bidib_highlevel_getter.c#L701)