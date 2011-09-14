Fix for: http://sourceforge.net/tracker/?func=detail&aid=3408170&group_id=83870&atid=570954

<pre><code>
diff --git a/src/viktrwlayer.c b/src/viktrwlayer.c
index f4171d2..3d8119d 100644
--- a/src/viktrwlayer.c
+++ b/src/viktrwlayer.c
@@ -1614,6 +1614,14 @@ gboolean vik_trw_layer_sublayer_toggle_visible ( VikTrwLayer *l, gint subtype, g
   return TRUE;
 }
 
+/*
+ * Return a property about tracks for this layer
+ */
+gint vik_trw_layer_get_property_tracks_line_thickness ( VikTrwLayer *vtl )
+{
+  return vtl->line_thickness;
+}
+
 // Structure to hold multiple track information for a layer
 typedef struct {
   gdouble length;
diff --git a/src/viktrwlayer.h b/src/viktrwlayer.h
index 7ce4ddc..fdc7a39 100644
--- a/src/viktrwlayer.h
+++ b/src/viktrwlayer.h
@@ -58,6 +58,8 @@ void vik_trw_layer_free ( VikTrwLayer *trwlayer );
 VikTrwLayer *vik_trw_layer_create ( VikViewport *vp );
 gboolean vik_trw_layer_properties ( VikTrwLayer *vtl, gpointer vp );
 
+gint vik_trw_layer_get_property_tracks_line_thickness ( VikTrwLayer *vtl );
+
 void vik_trw_layer_add_waypoint ( VikTrwLayer *vtl, gchar *name, VikWaypoint *wp );
 void vik_trw_layer_add_track ( VikTrwLayer *vtl, gchar *name, VikTrack *t );
 VikWaypoint *vik_trw_layer_get_waypoint ( VikTrwLayer *vtl, gchar *name );
diff --git a/src/vikviewport.c b/src/vikviewport.c
index 15bedf6..d1a3775 100644
--- a/src/vikviewport.c
+++ b/src/vikviewport.c
@@ -647,6 +647,12 @@ gboolean vik_viewport_get_draw_highlight ( VikViewport *vvp )
   return vvp->draw_highlight;
 }
 
+void vik_viewport_set_highlight_thickness ( VikViewport *vvp, gint thickness )
+{
+  // Otherwise same GDK_* attributes as in vik_viewport_new_gc
+  gdk_gc_set_line_attributes ( vvp->highlight_gc, thickness, GDK_LINE_SOLID, GDK_CAP_ROUND, GDK_JOIN_ROUND );  
+}
+
 void vik_viewport_sync ( VikViewport *vvp )
 {
   g_return_if_fail ( vvp != NULL );
diff --git a/src/vikviewport.h b/src/vikviewport.h
index bbdf1a7..0bc94f9 100644
--- a/src/vikviewport.h
+++ b/src/vikviewport.h
@@ -153,6 +153,8 @@ void vik_viewport_draw_logo ( VikViewport *vvp );
 void vik_viewport_set_draw_highlight ( VikViewport *vvp, gboolean draw_highlight );
 gboolean vik_viewport_get_draw_highlight ( VikViewport *vvp );
 
+void vik_viewport_set_highlight_thickness ( VikViewport *vvp, gint thickness );
+
 /* Color/graphics context management */
 void vik_viewport_set_background_color ( VikViewport *vvp, const gchar *color );
 const gchar *vik_viewport_get_background_color ( VikViewport *vvp );
diff --git a/src/vikwindow.c b/src/vikwindow.c
index b76b519..f64aa9b 100644
--- a/src/vikwindow.c
+++ b/src/vikwindow.c
@@ -2736,6 +2736,8 @@ void vik_window_set_selected_trw_layer ( VikWindow *vw, gpointer vtl )
   vw->selected_waypoint  = NULL;
   vw->selected_waypoints = NULL;
   vw->selected_name      = NULL;
+  // Set highlight thickness
+  vik_viewport_set_highlight_thickness ( vw->viking_vvp, vik_trw_layer_get_property_tracks_line_thickness (vw->containing_vtl) );
 }
 gpointer vik_window_get_selected_track ( VikWindow *vw )
@@ -2770,7 +2774,10 @@ void vik_window_set_selected_track ( VikWindow *vw, gpointer *vt, gpointer vtl,
   vw->selected_tracks    = NULL;
   vw->selected_waypoint  = NULL;
   vw->selected_waypoints = NULL;
+  // Set highlight thickness
+  vik_viewport_set_highlight_thickness ( vw->viking_vvp, vik_trw_layer_get_property_tracks_line_thickness (vw->containing_vtl) );
 }
+
 gpointer vik_window_get_selected_waypoints ( VikWindow *vw )
 {
   return vw->selected_waypoints;

</code></pre>