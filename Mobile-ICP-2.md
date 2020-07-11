// On Click of Call
    public void callStore(View view) {
        Intent callIntent = new Intent(Intent.ACTION_CALL);
        callIntent.setData(Uri.parse("tel:22"));
        // Redirecting to Email Intent
        startActivity(Intent.createChooser(callIntent, ""));
    }