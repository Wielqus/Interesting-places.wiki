## Material Design

https://material.io/develop/android/

Należy zwrócić uwagę że my korzystamy z _**android.support.design**_ a nie z _**com.google.android.material**_ a więc przykładowo zamiast

`<com.google.android.material.button.MaterialButton
    android:id="@+id/material_button"
    android:layout_width="wrap_content"
    android:layout_height="wrap_content"
    android:text="@string/button_label_enabled"/>`

należy użyć

`<android.support.design.button.MaterialButton
            android:layout_width="100dp"
            android:layout_height="match_parent"
            android:layout_marginStart="0dp"
            android:layout_marginTop="0dp"
            android:layout_marginEnd="0dp"
            android:layout_marginBottom="0dp" />`

## FireBase

https://firebase.google.com/

## GoogleMaps

https://developers.google.com/maps/documentation/android-sdk/intro