![](https://github.com/F2021-ECSE223/ecse223-group-project-p3/blob/1e559169c0f0a4ecc77e36a0eea101d4a4e2dded/image.png)

<h2>Assignment state machine</h2>
<p>When the assignment is constructed, it starts in the Assigned state. From there it can be cancelled, paid for or started, going to the Cancelled or Paid states respectively. If it is started from the Assigned state, the member associated to the assignment will be banned. From the Paid state, the assignment can once again be cancelled, which refunds the member 50% and places the assignment in the Cancelled state or it can be started, going to the Started state. In the Started state, the assignment can once again be cancelled, refunding the member 10% this time and placng the assignment in the Cancelled state, or it can be finished, going to the Finished state.</p>
<h2>Member state machine</h2>
<p>The member starts in the Unbanned state, and if they are banned, they go into the Banned state.</p>