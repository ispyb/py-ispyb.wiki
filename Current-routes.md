## Exi

### container
* {token}/proposal/{proposal}/container/{containerIds}/beamline/{beamlines}/samplechangerlocation/update
* {token}/proposal/{proposal}/container/{containerIds}/samplechangerlocation/empty
* {token}/proposal/{proposal}/containers

### dewar

* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/label
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/labels
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/list
* GET {token}/proposal/{proposal}/dewar/list
* GET {token}/proposal/{proposal}/dewar/status/{status}/list
* GET {token}/proposal/{proposal}/dewar/session/{sessionId}/list
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/remove -> DELETE
* POST {token}/proposal/{proposal}/shipping/{shippingId}/dewar/save
* POST {token}/dewar/updateStatus

### proposal
* GET {token}/proposal/list
* GET {token}/proposal/{proposal}/info/get
* GET {token}/proposal/session/{sessionId}/list
* GET {token}/proposal/{proposal}/technique/{technique}/get
* GET {token}/proposal/{proposal}/update ->PATCH
* GET {token}/proposal/updateProposalsByToken
* GET {token}/proposal/proposalId
* GET {token}/proposal/{proposal}/ligands/list
* POST {token}/proposal/{proposal}/structure/save

### session
* POST {token}/proposal/{proposal}/mx/session/{sessionId}/comments/save
* GET {token}/session/list
* GET {token}/proposal/{proposal}/session/list
* GET {token}/proposal/{proposal}/session/sessionId/{sessionId}/list
* GET {token}/proposal/{proposal}/session/date/{startdate}/{enddate}/list
* GET {token}/proposal/session/date/{startdate}/{enddate}/list
* GET {token}/proposal/session/beamlineoperator/{beamlineOperator}/list

### shipping
* GET {token}/proposal/{proposal}/shipping/labcontact/smis/list
* GET {token}/proposal/{proposal}/shipping/labcontact/list
* GET {token}/proposal/{proposal}/shipping/labcontact/{labcontactId}/get
* POST {token}/proposal/{proposal}/shipping/labcontact/save
* GET {token}/proposal/{proposal}/shipping/list
* GET{token}/proposal/{proposal}/shipping/{shippingId}/get
* GET {token}/proposal/{proposal}/shipping/{shippingId}/status/{status}/update
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/puck/add
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/containerType/{containerType}/capacity/{capacity}/container/add
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/puck/{containerId}/get
* GET {token}/proposal/{proposal}/shipping/{shippingId}/history
* POST {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/puck/{containerId}/save
* POST {token}/proposal/{proposal}/shipping/{shippingId}/dewars/add
* GET {token}/proposal/{proposal}/shipping/{shippingId}/dewar/{dewarId}/puck/{containerId}/remove
* GET {token}/proposal/{proposal}/shipping/{shippingId}/remove ->DELETE
* GET {token}/proposal/{proposal}/shipping/{shippingId}/datacollecitons/list
* POST {token}/proposal/{proposal}/shipping/save

### user_portal
* POST {token}/userportal/ingest
* POST {token}/userportal/updatebydates




