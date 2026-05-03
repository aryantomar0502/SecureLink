<script>
  import "../app.css";
  const year = new Date().getFullYear();
</script>

<div class="min-h-screen flex flex-col">
  <main class="flex-1">
    <slot />
  </main>

  <footer class="bg-gray-900 text-gray-300 border-t border-gray-800 py-6">
    <div
      class="max-w-4xl mx-auto px-6 flex flex-col md:flex-row md:justify-between items-center gap-3 text-sm md:text-base"
    >
      <!-- GitHub link -->
      

      <!-- License and author -->
      <!-- License and author -->
<p class="text-gray-400 text-left">
  SecureLink © {year}
</p>
    </div>
  </footer>
</div>
