<script lang="ts">
  import { standby } from "$lib/state/standby.svelte";
  import { appApi, toLocalVideoPath, toMediaUrl } from "$lib/tauri/api";

  let videoEl: HTMLVideoElement | undefined = $state();
  let playbackError = $state<string | null>(null);

  $effect(() => {
    const url = standby.currentVideoUrl;
    const video = videoEl;
    if (!video || !url) return;

    let active = true;
    playbackError = null;
    void (async () => {
      try {
        const isRemoteUrl = /^https?:\/\//i.test(url)
          && !/^https?:\/\/asset\.localhost(?:\/|$)/i.test(url);
        const source = isRemoteUrl
          ? url
          : await appApi.getVideoSource(toLocalVideoPath(url));
        if (!active) return;
        video.src = /^https?:\/\//i.test(source) ? source : toMediaUrl(source);
        video.load();
        await video.play();
      } catch (error) {
        if (!active) return;
        const message = error instanceof Error ? error.message : String(error);
        console.error("Failed to play ambient video", { url, error });
        playbackError = `Could not play video: ${message}`;
      }
    })();

    return () => {
      active = false;
      video.pause();
      video.removeAttribute("src");
      video.load();
    };
  });

  function handleMediaError(): void {
    const error = videoEl?.error;
    if (!error) return;
    console.error("Ambient video media error", {
      source: videoEl?.currentSrc,
      code: error.code,
      message: error.message,
    });
    playbackError = `Video playback failed (media error ${error.code})`;
  }
</script>

<!-- bg-black — otherwise, with no video configured (as on a fresh install),
     this is just an empty transparent div and the OS-transparent window
     shows the desktop straight through it behind the "No videos available"
     text. Matches PictureFrameView's own fallback. -->
<div class="relative flex h-full w-full items-center justify-center overflow-hidden bg-black">
  {#if standby.currentVideoUrl}
    <!-- svelte-ignore a11y_media_has_caption -->
    <video
      bind:this={videoEl}
      muted
      loop
      playsinline
      onerror={handleMediaError}
      class="h-full w-full object-cover"
    ></video>
  {:else}
    <div class="flex flex-col items-center gap-4 text-center text-white/60">
      <span class="text-5xl">🎬</span>
      <p class="text-2xl">No videos available</p>
      <p class="text-base opacity-70">Add videos in settings</p>
    </div>
  {/if}
  {#if playbackError}
    <p class="pointer-events-none absolute bottom-4 max-w-[90%] rounded bg-black/80 p-3 text-center text-sm text-red-200">
      {playbackError}
    </p>
  {/if}
</div>
