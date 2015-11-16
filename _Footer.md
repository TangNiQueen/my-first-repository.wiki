package com.tangni.togglelibdemo;

import android.app.Activity;
import android.os.Bundle;
import android.widget.Toast;

import com.tangni.togglelib.SlidingToggle;
import com.tangni.togglelib.SlidingToggle.OnToggleChangedListener;

public class MainActivity extends Activity {

	@Override
	protected void onCreate(Bundle savedInstanceState) {
		super.onCreate(savedInstanceState);
		setContentView(R.layout.activity_main);
		SlidingToggle st = (SlidingToggle) findViewById(R.id.slide_toggle);
		st.setOnToggleChangedListener(new OnToggleChangedListener() {
			
			@Override
			public void setToggleChange(SlidingToggle stView, boolean flag) {
					if (flag) {
						Toast.makeText(getApplicationContext(), "开关打开了,出来吧", 0).show();
					}else{
						Toast.makeText(getApplicationContext(), "开关关闭了,进去吧", 0).show();
					}
			}
		});
	}

}
