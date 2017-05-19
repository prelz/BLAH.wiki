## HTCondor specific attributes
### condor_use_queue_as_sched
**Values: 'yes' or 'no'**  
If set to yes, the queue argument is used with -name option in all the condor commands (condor_submit, condor_rm, etc.).  
If the queue argument is in the form "A/B", it gets split at the '/' character.The A part is used for the -name option, and the B one with the -pool option.