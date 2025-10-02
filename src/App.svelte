<script>
  import { onMount } from 'svelte';
  import Gun from 'gun';

  let localVideo;
  let remoteVideo;
  const gun = Gun();
  const room = gun.get('webrtc-room');
  const peer = new RTCPeerConnection({
    iceServers: [{ urls: 'stun:stun.l.google.com:19302' }]
  });

  onMount(async () => {
    const stream = await navigator.mediaDevices.getUserMedia({ video: true, audio: true });
    localVideo.srcObject = stream;
    stream.getTracks().forEach(track => peer.addTrack(track, stream));

    peer.ontrack = event => {
      remoteVideo.srcObject = event.streams[0];
    };

    peer.onicecandidate = event => {
      if (event.candidate) {
        room.get('ice').set({ candidate: event.candidate });
      }
    };

    room.get('ice').map().on(data => {
      if (data.candidate) {
        peer.addIceCandidate(new RTCIceCandidate(data.candidate));
      }
    });

    // Listen for offer and respond
    room.get('offer').on(async data => {
      const remoteDesc = new RTCSessionDescription({ type: 'offer', sdp: data.sdp });
      await peer.setRemoteDescription(remoteDesc);
      const answer = await peer.createAnswer();
      await peer.setLocalDescription(answer);
      room.get('answer').put({ sdp: answer.sdp });
    });

    // Create and send offer
    const offer = await peer.createOffer();
    await peer.setLocalDescription(offer);
    room.get('offer').put({ sdp: offer.sdp });

    // Listen for answer
    room.get('answer').on(data => {
      const remoteDesc = new RTCSessionDescription({ type: 'answer', sdp: data.sdp });
      peer.setRemoteDescription(remoteDesc);
    });
  });
</script>

<style>
  video {
    width: 45%;
    margin: 1rem;
    border: 2px solid #ccc;
    border-radius: 8px;
  }
</style>

<h2>🔗 Svelte WebRTC + Gun.js</h2>
<div>
  <video bind:this={localVideo} autoplay muted playsinline></video>
  <!-- svelte-ignore a11y_media_has_caption -->
  <video bind:this={remoteVideo} autoplay playsinline></video>
</div>

